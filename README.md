# Magic Hour Editor Kit

[![npm](https://img.shields.io/npm/v/@magichourhq/editor-kit)](https://www.npmjs.com/package/@magichourhq/editor-kit)

The logic of the video generation flow shared by Magic Hour's design editor apps for Framer, Adobe Express and Canva. A person picks an image or writes a brief, the app generates a short video with the [Magic Hour API](https://docs.magichour.ai), and the editor host inserts it into the design. The package has no UI and no CSS. The Framer and Adobe Express apps carry their own plain-HTML panel on top of it. It is built on [`@magichourhq/browser-client`](https://github.com/magichourhq/browser-client).

```sh
npm install @magichourhq/editor-kit
```

> [!WARNING]
> The API key is the key of the person using the app, which they enter themselves. Anyone using the page can read it. Never ship a shared key.

The accepted project ID is saved before the app waits, so a generation that was interrupted can be resumed without paying again.

## Usage

In a browser app, open one panel per design. Save this as `host.ts`. Pass a storage key unique to the current user and design, and an object with an `insertVideo` callback that adds the finished MP4 to the design. Only the project ID goes into `localStorage`.

```ts
import { DesignVideo } from "@magichourhq/editor-kit";

export async function openVideoPanel(
  storageKey: string,
  editor: Pick<DesignVideo.EditorHost, "insertVideo" | "captureImage" | "prepareGeneration">,
) {
  const panel = new DesignVideo.VideoPanel({
    ...editor,
    name: "Framer", // Used in the project name, "Magic Hour for Framer"
    selectionLabel: "Use selected image",
    store: {
      load: async () => localStorage.getItem(storageKey),
      save: async (id) => {
        if (id) localStorage.setItem(storageKey, id);
        else localStorage.removeItem(storageKey);
      },
    },
  });

  await panel.init();
  const state = panel.snapshot();
  if (state.error) throw new Error(state.message);
  return panel;
}
```

The callback receives `blob`, `url`, `id`, `credits` and `expiresAt`. Throw a `DesignVideo.EditorInsertionError` to show a code if insertion fails. Optionally supply `captureImage` to return the selected image as a blob and label, or `prepareGeneration` to reject an unsupported design before a paid request.

## Building a UI

Save this as `actions.ts`. Await `openVideoPanel` before enabling the button. Call `addVideo` only when the user clicks. If `savedId` is set, label the button **Resume and insert**. This retrieves the saved project without a new charge and ignores the prompt. Otherwise, **Generate and insert** starts a paid generation.

```ts
import type { DesignVideo } from "@magichourhq/editor-kit";

export async function addVideo(panel: DesignVideo.VideoPanel, apiKey: string, prompt: string) {
  const current = panel.snapshot();
  if (current.busy) return current;

  if (current.savedId) {
    await panel.resume(apiKey, current.savedId);
  } else {
    await panel.generate(apiKey, { prompt, duration: 5, resolution: "720p", aspectRatio: "16:9" });
  }

  const state = panel.snapshot();
  if (!state.error && state.result) await panel.insert(apiKey);
  return panel.snapshot();
}
```

Show the returned `message`, including any error. In React, call `useSyncExternalStore` inside a component with `panel.subscribe` and `panel.snapshot` to track progress. Wait for the user to choose a new generation before calling `reset()` to clear the saved ID.

The state has `ready`, `busy`, `message`, `error`, `savedId`, `source` and `result`. Other methods are `capture()`, `selectFile(file)`, `removeImage()`, `stop()` and `dispose()`. `DesignVideo` also has `VideoService`, `validateImage`, `projectId`, `videoMetadata` and `videoPoster`.

## Translations

Every message has a fixed `id`. Pass `formatMessage` in the second argument of `DesignVideo.VideoPanel` to translate them, and add `messageCatalog()` to your source-language file so your translators get the strings. Errors from the API come from `@magichourhq/browser-client`, which has its own `messageCatalog()`.

```ts
import { messageCatalog } from "@magichourhq/editor-kit";
import { messageCatalog as clientCatalog } from "@magichourhq/browser-client";

const messagesEn = { ...clientCatalog(), ...messageCatalog() };
```
