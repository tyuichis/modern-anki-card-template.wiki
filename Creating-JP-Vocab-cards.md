The new `cloze-jp-vocab` cards are ready to use with **Yomitan** (or equivalent), starting with the release of v2.1.0.

> [!NOTE]
> This guide assumes you've already set up the **Yomitan → Anki** integration. It only takes about 5 minutes.  
> For setup instructions, visit [Yomichan's integration guide](https://yomitan.wiki/anki/) before continuing here.

---

### Anki Cards – *Terms* Tab

**Deck:** `<your-anki-deck-name>`  
**Model:** `Modern Cloze - JP Vocab [v2]` (or `Modern Cloze - JP Vocab [v2][ja]` for Japanese UI)

| **Field**              | **Value**                                        |
|------------------------|--------------------------------------------------|
| Cloze Text             | `{{c1::{clipboard-image}}} <br> {{c2::{furigana}}}` |
| Word Category          | *(leave empty)*                                  |
| Sentence               | `{sentence}`                                     |
| Pitch Accent           | `{pitch-accents}`                                |
| Pitch Accent Graph     | `{pitch-accent-graphs}`                          |
| Audio                  | `{audio}`                                        |
| Source                 | `{url}, {dictionary}`                            |
| Details                | *(leave empty)*                                  |

<img src="https://github.com/user-attachments/assets/3559146e-0ad4-476f-a6c0-0242d90964b2" alt="yomichan-anki-fields" width="600px">

> [!NOTE]
> `{clipboard-image}` can be an image, short video, or audio. 
> 
> If you're using audio in the Cloze field, **remove `{audio}`** from the Audio field to avoid playing the same sound twice.

> [!IMPORTANT]
> `clipboard-image` only works with `.png` files.  
>
> See: [yomitan issue #129](https://github.com/yomidevs/yomitan/issues/129)