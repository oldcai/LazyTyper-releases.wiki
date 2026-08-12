# Can each Style use a different model?

中文版本：<https://github.com/oldcai/LazyTyper-releases/wiki/Per-Style-Model-Config-ZH>

Yes.

If you want **different Styles to use different models**, first make sure **Advanced Mode** is enabled.

## Where do I enable it?

Go to:

- **Styles**
- the **settings button on the right side of the Styles header**
- turn on **Advanced Mode**

After that, each Style can have its own model configuration instead of all Styles appearing to share the same one.

## What if changing one model seems to change all of them?

That usually means **Advanced Mode is not enabled**, so you are still looking at the simplified shared configuration view.

Open the **settings button next to Styles**, enable **Advanced Mode**, and then check the per-Style model settings again.

## Notes

- In most cases this is not a bug, but a result of **Advanced Mode not being enabled**.
- If Advanced Mode is already on and the models still cannot be saved independently per Style, please open an issue and include:
  - operating system
  - app version
  - exact reproduction steps
  - screenshots

## Related

- [Use one default AI polishing Style everywhere](https://github.com/oldcai/LazyTyper-releases/wiki/Global-Default-AI-Polishing-Style)
- [Use custom AI model names](https://github.com/oldcai/LazyTyper-releases/wiki/Use-Custom-AI-Model-Names)
