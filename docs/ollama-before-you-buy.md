# Will a new GPU fix my slow local LLM?

Before you price a card, try a job with an answer you can check. You want to learn two things about your present computer. Does the model get the job right? How long are you willing to wait for that answer?

### Try it with a model you already have in Ollama

1. Run `ollama list`. Copy the **NAME** and **ID** of a local model you already downloaded. Run `ollama run NAME`, replacing `NAME` with the name you copied. Keep the first run separate because it may include time to load the model.
2. Paste this fictional note and question together.

   > The delivery was booked for Monday at 9 a.m. The warehouse moved it to Wednesday at 2 p.m. The driver has not been assigned. When should someone be at the loading dock, and who will drive?

   The answer should say **Wednesday at 2 p.m.** and **driver unassigned**. An answer that sends someone to the dock on Monday or invents a driver's name fails, however quickly it arrives.
3. Run `ollama ps` in another terminal while the model is loaded. Copy **PROCESSOR** and, if shown, **CONTEXT**. The processor field shows where the model is loaded. A CPU/GPU split can be worth investigating if the wait is too long. [Ollama FAQ](https://docs.ollama.com/faq#how-can-i-tell-if-my-model-was-loaded-onto-the-gpu)
4. With the model warm, type `/bye`, run `ollama run NAME` again and repeat the prompt. Time the first visible words and the finished answer from the moment you send it. A repeat may reuse cached prompt text. For the second column, start another fresh chat while the model is still warm and send a **previously unseen** document of the length you actually use. Choose one with an answer you can verify. Set a wait you would accept before you time either job.

| Write down | Short note, warm exact repeat | Your document, warm first exposure |
|---|---|---|
| Exact model, ID and context setting | | |
| CPU/GPU placement | | |
| Longest wait you'd accept | | |
| Seconds to first words / finished answer | | |
| Correct details / missed or invented details | | |

In a two-run check with `qwen3:0.6b` on CPU, the first answer sent someone to the dock at 2 p.m. and said the driver was unassigned. On the warm repeat it told them to arrive at **9 a.m.** The prompt was identical. Both replies also mentioned Wednesday at 2 p.m., so a search for those words would have passed the bad instruction. Read the action the answer actually recommends.

### Decide what to try next

- **The answer was wrong.** Try clearer instructions or another suitable model with the same document. Repeat the check. If a better answer needs a larger model, you now have a reason to investigate capacity.
- **The answer was right and arrived in time.** Keep the current setup for this task. Save the result so you can compare it when your needs change.
- **The answer was right but too slow.** If the requested context is much longer than your document and answer require, try a smaller setting that still fits both. For a fair comparison, run the following sequence under **each** setting. Unload your test model with `ollama stop NAME`, start it under the chosen setting, then warm it with the same unrelated short prompt. From a fresh chat send the same test document once, then send it again in another fresh chat. Compare first exposures with first exposures and repeats with repeats. Keep the model, number of users and other running work the same. Check placement, correctness and both waits. If the wait is still too long, you can give a prospective upgrade a concrete target.

One Windows lab run shows why file size alone is a poor shopping guide. Ollama listed a 523 MB download for the Q4_K_M `qwen3:0.6b` package. With a 2,048-token context, its CPU run reported 784 MB loaded. Both figures use decimal MB rounded to the nearest whole number. The second figure is a snapshot of that loaded model. Total machine memory and peak use need separate measurements.

*The Local LLM Home Lab* takes you from choosing a model for your computer to running it, checking answers against your own documents and deciding what would justify an upgrade. Choose your format on Amazon US. [Kindle](https://www.amazon.com/dp/B0HPRPRCTL?maas=maas_adg_89E71ECC231EF73F5A21DE3DA3147ACB_afap_abs&ref_=aa_maas&tag=maas) · [Paperback](https://www.amazon.com/dp/B0HPRFZVQW?maas=maas_adg_5E9D88467FECEC4A7C5E3D88D9F45FB7_afap_abs&ref_=aa_maas&tag=maas)
