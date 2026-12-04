# Genetic Chickengineering Reborn

Rewritten by ybw0014.

![License](https://img.shields.io/github/license/ybw0014/GeneticChickengineering-Reborn) 

## Download

Download from:

- [Blob builds](https://blob.build/project/GeneticChickengineering-Reborn)
- [Guizhan Builds![Build Status](https://builds.guizhanss.com/ybw0014/GeneticChickengineering-Reborn/master/badge.svg)](https://builds.guizhanss.com/ybw0014/GeneticChickengineering-Reborn/master)

## Overview

Genetic Chickengineering is an original implementation of resource chickens
heavily inspired by SetyCz's popular Forge mod Chicken. 
The main difference between the two is that while Chicken has a predetermined
tree of chicken breeding, Genetic Chickengineering uses a very basic simulation
of genetics to determine chicken progression (meaning you may want to brush up
on [Punnett squares](https://en.wikipedia.org/wiki/Punnett_square)).

This is a mid- to late-game addon for
[Slimefun](https://github.com/Slimefun/Slimefun4). Furthermore, it uses
Paper-specific API calls, and as such will not work on Spigot servers.

## Plugin Basics
*See the*
[*wiki*](https://docs.ybw0014.dev/genetic-chickengineering/)
*for more detailed information*

Overworld chickens have almost completely become the dominant, "normal" chickens
that we know and love today, however there are certain chickens that carry
latent powers. With the right tools, time, and care, these latent powers may be
able to be uncovered, and the true potential of chickens can be unlocked.

The first step in genetically enhancing your chickens is to craft a Chicken Net
and turn some chickens into Pocket Chickens. Next, build a Genetic Sequencer to
analyze the Pocket Chicken and learn its genotypes. When you've collected two or
more favorable chickens, craft a Private Coop and leave your chickens to their
business. After some time, they'll roll the genetic dice and make a baby! From
there, release the chicken and let them grow into an adult, and the cycle can
continue.

Eventually, your efforts will be rewarded with a special chicken that can
produce resources! However, they can't do it alone... This is where the
Excitation Chamber comes into play. Insert a chicken with at least one
homozygous recessive pair of alleles (one set of two lower-case letters) and
it will begin producing a resource! Not all chickens of a resource type will
produce resources at the same rate, though. Due to interference from
heterozygous allele pairs (one dominant and one recessive), chickens which have
only homozygous pairs will make resources faster than those with heterozygous
genes. Add some cargo nodes to the Excitation Chamber to keep a steady,
neverending supply of different resources!

See
[the sequence table](https://docs.ybw0014.dev/genetic-chickengineering/misc/sequencing-guide)
or your in-game Slimefun Guide to learn how to make specific resources, or just
start breeding chickens like crazy until you have all 64 varieties!

## Images

![A basic machine overview](/images/gce_machines.png)

------

![A baby chicken fresh out of the Genetic Sequencer](/images/gce_genseq.png)

------

![An experience chicken working](/images/gce_excham.png)

------

By default, a chicken will display its resource in a custom name after it has
been passed through a Genetic Sequencer. If the chicken already has a custom
name, then the resource will be appended to the end of that name. This feature
can be turned off globally in the plugin's `config.yml`.

![A nether quartz chicken named Crystal](/images/gce_names.png)

## Thanks

None of this would be possible if it weren't for TheBusyBiscuit's hard work on
Slimefun, as well as the tremendously helpful Developer's Guide. Furthermore, a 
significant portion of this addon uses similar or identical code from
MobCapturer, and this project would not have gotten off the ground without it.

For this reborn version, I (ybw0014) would like to thank the following people:

- @kii-chan-reloaded (for the original plugin)
- @xMikux (Traditional Chinese translation)
- @LobbyTech-MC (Simplified Chinese translation)
- @zimzaza4 (Make it compatible with Slimefun RC-27+)
- @CrispyXYZ (current maintainer for Simplified Chinese version, added Ultimate Exciation Chamber)

## Issues/Requests

If you have any issues or feature requests, feel free to open an issue about it.
If you're experiencing bugs, please provide any relevent server logs in your issue.

---

![chicken road](/images/chicken-from-zero.png)

# Complete 64-Chicken Breeding Guide | راهنمای کامل تولید ۶۴ مرغ

## English

This guide starts without assuming that the player already owns any resource chicken. It builds seven exact starter genotypes, then 57 additional chicken types. Follow the shared tables in order. The chicken name beside each DNA string is its **phenotype**; use the exact DNA, not the name alone, to choose parents.

**Genes:** `B C D F S W`. A dominant phenotype (`D` in phenotype notation) can be either homozygous dominant or heterozygous, such as `BB` or `Bb`. A recessive phenotype (`r`) requires two lowercase alleles, such as `bb`. The letter `D` in phenotype notation means “dominant”; in a DNA string, `D` is also the name of the third gene.

**Before starting:** obtain a Chicken Net, Genetic Sequencer, and Private Coop. Capture and sequence Overworld chickens. The starter table below assumes that, for each of the six listed one-gene carrier genotypes, you can find **two distinct Feather chickens with exactly that DNA**. This is a conditional starting method: the spawn frequency and availability of these exact wild genotypes have not been verified for every server or addon version. If you cannot find them, record the DNA you do find and adapt the starting crosses. A recessive allele absent from all available chickens cannot appear through ordinary inheritance alone.

In the first two starter rows, the same two individual `BbCCDDFFSSWW` parents can produce both Feather and Bone. Retain whichever appears first. All parents are separate birds, including when their DNA is identical; do not assume a single bird can breed with itself.

**How to use the network:** retain every listed parent, intermediate, and useful byproduct; grow offspring before reusing them. `H`, `A`, and `B` identify intermediates within one numbered target. `GOAL` is the requested target genotype. Do not discard dominant-looking chickens solely because of their phenotype: a heterozygote may carry valuable alleles. Later steps reuse previously produced birds, so follow the numbered order.

All probabilities are theoretical predictions for the **exact child DNA**, assuming independent Mendelian inheritance and independent births. Expected attempts are `1 / probability`, not a guarantee. For example, a 25% target averages four births but may take more or fewer. Useful byproducts can reduce real-world work. The plan is reproducible under its assumptions, not a proof of a globally optimal network; it has not been verified against every server configuration.

Aluminum Dust has phenotype `DDrDrr`, and Lead Dust has phenotype `DDDrrr`. `Feather (Father)` means the all-dominant phenotype in these tables; server display names can differ.

## فارسی

این راهنما فرض نمی‌کند بازیکن از قبل مرغ منبع‌ساز داشته باشد. ابتدا هفت ژنوتیپ پایه و سپس ۵۷ نوع دیگر ساخته می‌شوند. جدول‌های مشترک پایین را به‌ترتیب اجرا کنید. نام کنار DNA، **فنوتیپ** مرغ است؛ برای انتخاب والد فقط به نام اکتفا نکنید و DNA دقیق را بررسی کنید.

**ژن‌ها:** ترتیب `B C D F S W` است. در نماد فنوتیپ، `D` یعنی صفت غالب و می‌تواند مثل `BB` یا `Bb` باشد؛ `r` یعنی صفت مغلوب و باید مثل `bb` دو آلل کوچک داشته باشد. حرف `D` در نماد فنوتیپ به معنی «غالب» است؛ در رشتهٔ DNA، حرف `D` نام ژن سوم نیز هست.

**پیش از شروع:** Chicken Net، Genetic Sequencer و Private Coop تهیه کنید. مرغ‌های Overworld را بگیرید و DNA آن‌ها را بررسی کنید. جدول شروع فرض می‌کند برای هر یک از شش DNA حامل زیر، **دو مرغ Feather مجزا با همان DNA دقیق** پیدا شود. این روش آغازین مشروط است: امکان و فراوانی یافتن این ژنوتیپ‌های دقیق در تمام سرورها و نسخه‌ها تأیید نشده است. اگر پیدا نشدند، DNA مرغ‌های موجود را ثبت کنید و جفت‌های آغازین را با آن‌ها تطبیق دهید. آلل مغلوبی که در هیچ مرغ موجودی نباشد، با وراثت عادی به وجود نمی‌آید.

در دو ردیف اول جدول شروع، از یک جفت `BbCCDDFFSSWW` می‌توان هم Feather و هم Bone به دست آورد؛ هرکدام زودتر ظاهر شد نگه دارید. حتی وقتی DNA دو والد یکسان است، باید دو مرغ مجزا باشند؛ خودجفت‌گیری فرض نشده است.

**استفاده از شبکه:** والدها، واسطه‌ها و خروجی‌های جانبی مفید را نگه دارید و جوجه‌ها را پیش از استفاده به سن بلوغ برسانید. `H`، `A` و `B` شناسهٔ واسطه‌ها در همان هدف‌اند و `GOAL` ژنوتیپ هدف است. مرغ‌های ظاهراً غالب ممکن است حامل آلل مغلوب مفید باشند. چون مراحل بعد از مرغ‌های قبلی استفاده می‌کنند، ترتیب شماره‌ها را رعایت کنید.

احتمال‌ها پیش‌بینی نظری برای **DNA دقیق خروجی** هستند و استقلال وراثت و تولدها را فرض می‌کنند. میانگین تلاش برابر معکوس احتمال است و تضمین نیست؛ مثلاً احتمال ۲۵٪ به‌طور متوسط چهار تولد لازم دارد، اما نتیجهٔ واقعی ممکن است کمتر یا بیشتر باشد. خروجی‌های جانبی می‌توانند کار واقعی را کاهش دهند. این مسیر تحت فرض‌های ذکرشده قابل اجراست، اما بهینه‌بودن سراسری آن اثبات نشده و همهٔ تنظیمات سرورها آزمایش نشده‌اند.

فنوتیپ Aluminum Dust برابر `DDrDrr` و فنوتیپ Lead Dust برابر `DDDrrr` است. در جدول‌ها، `Feather (Father)` به فنوتیپ تمام‌غالب اشاره دارد؛ نام نمایشی ممکن است در سرورها متفاوت باشد.

## Starter crosses | جفت‌گیری‌های شروع

Two separate Feather chickens are required in each cross. | در هر جفت‌گیری دو مرغ Feather مجزا لازم است.

| Goal / هدف | Parent 1 DNA / DNA والد ۱ | Parent 2 DNA / DNA والد ۲ | Exact child DNA / DNA خروجی | Chance / احتمال | Average / میانگین |
|---|---|---|---|---:|---:|
| Feather | `BbCCDDFFSSWW` | `BbCCDDFFSSWW` | `BBCCDDFFSSWW` | 25% | 4 |
| Bone | `BbCCDDFFSSWW` | `BbCCDDFFSSWW` | `bbCCDDFFSSWW` | 25% | 4 |
| Cobblestone | `BBCcDDFFSSWW` | `BBCcDDFFSSWW` | `BBccDDFFSSWW` | 25% | 4 |
| Dirt | `BBCCDdFFSSWW` | `BBCCDdFFSSWW` | `BBCCddFFSSWW` | 25% | 4 |
| Flint | `BBCCDDFfSSWW` | `BBCCDDFfSSWW` | `BBCCDDffSSWW` | 25% | 4 |
| Sand | `BBCCDDFFSsWW` | `BBCCDDFFSsWW` | `BBCCDDFFssWW` | 25% | 4 |
| Water | `BBCCDDFFSSWw` | `BBCCDDFFSSWw` | `BBCCDDFFSSww` | 25% | 4 |

## Shared breeding network | شبکهٔ مشترک جفت‌گیری

Read target numbers in order; each line produces the exact child shown. | شماره‌ها را به ترتیب بخوانید؛ هر ردیف DNA دقیق خروجی را مشخص می‌کند.

| # | Target / هدف | Stage / مرحله | Parent 1 / والد ۱ | Parent 2 / والد ۲ | Child / خروجی | Chance / احتمال | Avg. / میانگین |
|---:|---|---|---|---|---|---:|---:|
| 1 | Coal | H | Cobblestone `BBccDDFFSSWW` | Bone `bbCCDDFFSSWW` | Feather (Father) `BbCcDDFFSSWW` | 100% | 1 |
| 1 | Coal | A | Feather (Father) `BbCcDDFFSSWW` | Cobblestone `BBccDDFFSSWW` | Cobblestone `BbccDDFFSSWW` | 25% | 4 |
| 1 | Coal | B | Feather (Father) `BbCcDDFFSSWW` | Bone `bbCCDDFFSSWW` | Bone `bbCcDDFFSSWW` | 25% | 4 |
| 1 | Coal | GOAL | Cobblestone `BbccDDFFSSWW` | Bone `bbCcDDFFSSWW` | Coal `bbccDDFFSSWW` | 25% | 4 |
| 2 | String | H | Dirt `BBCCddFFSSWW` | Bone `bbCCDDFFSSWW` | Feather (Father) `BbCCDdFFSSWW` | 100% | 1 |
| 2 | String | A | Feather (Father) `BbCCDdFFSSWW` | Dirt `BBCCddFFSSWW` | Dirt `BbCCddFFSSWW` | 25% | 4 |
| 2 | String | B | Feather (Father) `BbCCDdFFSSWW` | Bone `bbCCDDFFSSWW` | Bone `bbCCDdFFSSWW` | 25% | 4 |
| 2 | String | GOAL | Dirt `BbCCddFFSSWW` | Bone `bbCCDdFFSSWW` | String `bbCCddFFSSWW` | 25% | 4 |
| 3 | Leather | H | Flint `BBCCDDffSSWW` | Bone `bbCCDDFFSSWW` | Feather (Father) `BbCCDDFfSSWW` | 100% | 1 |
| 3 | Leather | A | Feather (Father) `BbCCDDFfSSWW` | Flint `BBCCDDffSSWW` | Flint `BbCCDDffSSWW` | 25% | 4 |
| 3 | Leather | B | Feather (Father) `BbCCDDFfSSWW` | Bone `bbCCDDFFSSWW` | Bone `bbCCDDFfSSWW` | 25% | 4 |
| 3 | Leather | GOAL | Flint `BbCCDDffSSWW` | Bone `bbCCDDFfSSWW` | Leather `bbCCDDffSSWW` | 25% | 4 |
| 4 | Sugar | H | Sand `BBCCDDFFssWW` | Bone `bbCCDDFFSSWW` | Feather (Father) `BbCCDDFFSsWW` | 100% | 1 |
| 4 | Sugar | A | Feather (Father) `BbCCDDFFSsWW` | Sand `BBCCDDFFssWW` | Sand `BbCCDDFFssWW` | 25% | 4 |
| 4 | Sugar | B | Feather (Father) `BbCCDDFFSsWW` | Bone `bbCCDDFFSSWW` | Bone `bbCCDDFFSsWW` | 25% | 4 |
| 4 | Sugar | GOAL | Sand `BbCCDDFFssWW` | Bone `bbCCDDFFSsWW` | Sugar `bbCCDDFFssWW` | 25% | 4 |
| 5 | Sponge | H | Water `BBCCDDFFSSww` | Bone `bbCCDDFFSSWW` | Feather (Father) `BbCCDDFFSSWw` | 100% | 1 |
| 5 | Sponge | A | Feather (Father) `BbCCDDFFSSWw` | Water `BBCCDDFFSSww` | Water `BbCCDDFFSSww` | 25% | 4 |
| 5 | Sponge | B | Feather (Father) `BbCCDDFFSSWw` | Bone `bbCCDDFFSSWW` | Bone `bbCCDDFFSSWw` | 25% | 4 |
| 5 | Sponge | GOAL | Water `BbCCDDFFSSww` | Bone `bbCCDDFFSSWw` | Sponge `bbCCDDFFSSww` | 25% | 4 |
| 6 | Diorite | H | Dirt `BBCCddFFSSWW` | Cobblestone `BBccDDFFSSWW` | Feather (Father) `BBCcDdFFSSWW` | 100% | 1 |
| 6 | Diorite | A | Feather (Father) `BBCcDdFFSSWW` | Dirt `BBCCddFFSSWW` | Dirt `BBCcddFFSSWW` | 25% | 4 |
| 6 | Diorite | B | Feather (Father) `BBCcDdFFSSWW` | Cobblestone `BBccDDFFSSWW` | Cobblestone `BBccDdFFSSWW` | 25% | 4 |
| 6 | Diorite | GOAL | Dirt `BBCcddFFSSWW` | Cobblestone `BBccDdFFSSWW` | Diorite `BBccddFFSSWW` | 25% | 4 |
| 7 | Andesite | H | Flint `BBCCDDffSSWW` | Cobblestone `BBccDDFFSSWW` | Feather (Father) `BBCcDDFfSSWW` | 100% | 1 |
| 7 | Andesite | A | Feather (Father) `BBCcDDFfSSWW` | Flint `BBCCDDffSSWW` | Flint `BBCcDDffSSWW` | 25% | 4 |
| 7 | Andesite | B | Feather (Father) `BBCcDDFfSSWW` | Cobblestone `BBccDDFFSSWW` | Cobblestone `BBccDDFfSSWW` | 25% | 4 |
| 7 | Andesite | GOAL | Flint `BBCcDDffSSWW` | Cobblestone `BBccDDFfSSWW` | Andesite `BBccDDffSSWW` | 25% | 4 |
| 8 | Gravel | H | Sand `BBCCDDFFssWW` | Cobblestone `BBccDDFFSSWW` | Feather (Father) `BBCcDDFFSsWW` | 100% | 1 |
| 8 | Gravel | A | Feather (Father) `BBCcDDFFSsWW` | Sand `BBCCDDFFssWW` | Sand `BBCcDDFFssWW` | 25% | 4 |
| 8 | Gravel | B | Feather (Father) `BBCcDDFFSsWW` | Cobblestone `BBccDDFFSSWW` | Cobblestone `BBccDDFFSsWW` | 25% | 4 |
| 8 | Gravel | GOAL | Sand `BBCcDDFFssWW` | Cobblestone `BBccDDFFSsWW` | Gravel `BBccDDFFssWW` | 25% | 4 |
| 9 | Ice | H | Water `BBCCDDFFSSww` | Cobblestone `BBccDDFFSSWW` | Feather (Father) `BBCcDDFFSSWw` | 100% | 1 |
| 9 | Ice | A | Feather (Father) `BBCcDDFFSSWw` | Water `BBCCDDFFSSww` | Water `BBCcDDFFSSww` | 25% | 4 |
| 9 | Ice | B | Feather (Father) `BBCcDDFFSSWw` | Cobblestone `BBccDDFFSSWW` | Cobblestone `BBccDDFFSSWw` | 25% | 4 |
| 9 | Ice | GOAL | Water `BBCcDDFFSSww` | Cobblestone `BBccDDFFSSWw` | Ice `BBccDDFFSSww` | 25% | 4 |
| 10 | Granite | H | Flint `BBCCDDffSSWW` | Dirt `BBCCddFFSSWW` | Feather (Father) `BBCCDdFfSSWW` | 100% | 1 |
| 10 | Granite | A | Feather (Father) `BBCCDdFfSSWW` | Flint `BBCCDDffSSWW` | Flint `BBCCDdffSSWW` | 25% | 4 |
| 10 | Granite | B | Feather (Father) `BBCCDdFfSSWW` | Dirt `BBCCddFFSSWW` | Dirt `BBCCddFfSSWW` | 25% | 4 |
| 10 | Granite | GOAL | Flint `BBCCDdffSSWW` | Dirt `BBCCddFfSSWW` | Granite `BBCCddffSSWW` | 25% | 4 |
| 11 | Clay | H | Sand `BBCCDDFFssWW` | Dirt `BBCCddFFSSWW` | Feather (Father) `BBCCDdFFSsWW` | 100% | 1 |
| 11 | Clay | A | Feather (Father) `BBCCDdFFSsWW` | Sand `BBCCDDFFssWW` | Sand `BBCCDdFFssWW` | 25% | 4 |
| 11 | Clay | B | Feather (Father) `BBCCDdFFSsWW` | Dirt `BBCCddFFSSWW` | Dirt `BBCCddFFSsWW` | 25% | 4 |
| 11 | Clay | GOAL | Sand `BBCCDdFFssWW` | Dirt `BBCCddFFSsWW` | Clay `BBCCddFFssWW` | 25% | 4 |
| 12 | Oak Log | H | Water `BBCCDDFFSSww` | Dirt `BBCCddFFSSWW` | Feather (Father) `BBCCDdFFSSWw` | 100% | 1 |
| 12 | Oak Log | A | Feather (Father) `BBCCDdFFSSWw` | Water `BBCCDDFFSSww` | Water `BBCCDdFFSSww` | 25% | 4 |
| 12 | Oak Log | B | Feather (Father) `BBCCDdFFSSWw` | Dirt `BBCCddFFSSWW` | Dirt `BBCCddFFSSWw` | 25% | 4 |
| 12 | Oak Log | GOAL | Water `BBCCDdFFSSww` | Dirt `BBCCddFFSSWw` | Oak Log `BBCCddFFSSww` | 25% | 4 |
| 13 | Gunpowder | H | Sand `BBCCDDFFssWW` | Flint `BBCCDDffSSWW` | Feather (Father) `BBCCDDFfSsWW` | 100% | 1 |
| 13 | Gunpowder | A | Feather (Father) `BBCCDDFfSsWW` | Sand `BBCCDDFFssWW` | Sand `BBCCDDFfssWW` | 25% | 4 |
| 13 | Gunpowder | B | Feather (Father) `BBCCDDFfSsWW` | Flint `BBCCDDffSSWW` | Flint `BBCCDDffSsWW` | 25% | 4 |
| 13 | Gunpowder | GOAL | Sand `BBCCDDFfssWW` | Flint `BBCCDDffSsWW` | Gunpowder `BBCCDDffssWW` | 25% | 4 |
| 14 | Kelp | H | Water `BBCCDDFFSSww` | Flint `BBCCDDffSSWW` | Feather (Father) `BBCCDDFfSSWw` | 100% | 1 |
| 14 | Kelp | A | Feather (Father) `BBCCDDFfSSWw` | Water `BBCCDDFFSSww` | Water `BBCCDDFfSSww` | 25% | 4 |
| 14 | Kelp | B | Feather (Father) `BBCCDDFfSSWw` | Flint `BBCCDDffSSWW` | Flint `BBCCDDffSSWw` | 25% | 4 |
| 14 | Kelp | GOAL | Water `BBCCDDFfSSww` | Flint `BBCCDDffSSWw` | Kelp `BBCCDDffSSww` | 25% | 4 |
| 15 | Slime | H | Water `BBCCDDFFSSww` | Sand `BBCCDDFFssWW` | Feather (Father) `BBCCDDFFSsWw` | 100% | 1 |
| 15 | Slime | A | Feather (Father) `BBCCDDFFSsWw` | Water `BBCCDDFFSSww` | Water `BBCCDDFFSsww` | 25% | 4 |
| 15 | Slime | B | Feather (Father) `BBCCDDFFSsWw` | Sand `BBCCDDFFssWW` | Sand `BBCCDDFFssWw` | 25% | 4 |
| 15 | Slime | GOAL | Water `BBCCDDFFSsww` | Sand `BBCCDDFFssWw` | Slime `BBCCDDFFssww` | 25% | 4 |
| 16 | Gold | H | Diorite `BBccddFFSSWW` | String `bbCCddFFSSWW` | Dirt `BbCcddFFSSWW` | 100% | 1 |
| 16 | Gold | A | Dirt `BbCcddFFSSWW` | Diorite `BBccddFFSSWW` | Diorite `BbccddFFSSWW` | 25% | 4 |
| 16 | Gold | B | Dirt `BbCcddFFSSWW` | String `bbCCddFFSSWW` | String `bbCcddFFSSWW` | 25% | 4 |
| 16 | Gold | GOAL | Diorite `BbccddFFSSWW` | String `bbCcddFFSSWW` | Gold `bbccddFFSSWW` | 25% | 4 |
| 17 | Netherrack | H | Andesite `BBccDDffSSWW` | Leather `bbCCDDffSSWW` | Flint `BbCcDDffSSWW` | 100% | 1 |
| 17 | Netherrack | A | Flint `BbCcDDffSSWW` | Andesite `BBccDDffSSWW` | Andesite `BbccDDffSSWW` | 25% | 4 |
| 17 | Netherrack | B | Flint `BbCcDDffSSWW` | Leather `bbCCDDffSSWW` | Leather `bbCcDDffSSWW` | 25% | 4 |
| 17 | Netherrack | GOAL | Andesite `BbccDDffSSWW` | Leather `bbCcDDffSSWW` | Netherrack `bbccDDffSSWW` | 25% | 4 |
| 18 | Glass | H | Gravel `BBccDDFFssWW` | Sugar `bbCCDDFFssWW` | Sand `BbCcDDFFssWW` | 100% | 1 |
| 18 | Glass | A | Sand `BbCcDDFFssWW` | Gravel `BBccDDFFssWW` | Gravel `BbccDDFFssWW` | 25% | 4 |
| 18 | Glass | B | Sand `BbCcDDFFssWW` | Sugar `bbCCDDFFssWW` | Sugar `bbCcDDFFssWW` | 25% | 4 |
| 18 | Glass | GOAL | Gravel `BbccDDFFssWW` | Sugar `bbCcDDFFssWW` | Glass `bbccDDFFssWW` | 25% | 4 |
| 19 | Lapis | H | Ice `BBccDDFFSSww` | Sponge `bbCCDDFFSSww` | Water `BbCcDDFFSSww` | 100% | 1 |
| 19 | Lapis | A | Water `BbCcDDFFSSww` | Ice `BBccDDFFSSww` | Ice `BbccDDFFSSww` | 25% | 4 |
| 19 | Lapis | B | Water `BbCcDDFFSSww` | Sponge `bbCCDDFFSSww` | Sponge `bbCcDDFFSSww` | 25% | 4 |
| 19 | Lapis | GOAL | Ice `BbccDDFFSSww` | Sponge `bbCcDDFFSSww` | Lapis `bbccDDFFSSww` | 25% | 4 |
| 20 | Iron | H | Granite `BBCCddffSSWW` | Leather `bbCCDDffSSWW` | Flint `BbCCDdffSSWW` | 100% | 1 |
| 20 | Iron | A | Flint `BbCCDdffSSWW` | Granite `BBCCddffSSWW` | Granite `BbCCddffSSWW` | 25% | 4 |
| 20 | Iron | B | Flint `BbCCDdffSSWW` | Leather `bbCCDDffSSWW` | Leather `bbCCDdffSSWW` | 25% | 4 |
| 20 | Iron | GOAL | Granite `BbCCddffSSWW` | Leather `bbCCDdffSSWW` | Iron `bbCCddffSSWW` | 25% | 4 |
| 21 | Iron Dust | H | Clay `BBCCddFFssWW` | Sugar `bbCCDDFFssWW` | Sand `BbCCDdFFssWW` | 100% | 1 |
| 21 | Iron Dust | A | Sand `BbCCDdFFssWW` | Clay `BBCCddFFssWW` | Clay `BbCCddFFssWW` | 25% | 4 |
| 21 | Iron Dust | B | Sand `BbCCDdFFssWW` | Sugar `bbCCDDFFssWW` | Sugar `bbCCDdFFssWW` | 25% | 4 |
| 21 | Iron Dust | GOAL | Clay `BbCCddFFssWW` | Sugar `bbCCDdFFssWW` | Iron Dust `bbCCddFFssWW` | 25% | 4 |
| 22 | Gold Dust | H | Oak Log `BBCCddFFSSww` | Sponge `bbCCDDFFSSww` | Water `BbCCDdFFSSww` | 100% | 1 |
| 22 | Gold Dust | A | Water `BbCCDdFFSSww` | Oak Log `BBCCddFFSSww` | Oak Log `BbCCddFFSSww` | 25% | 4 |
| 22 | Gold Dust | B | Water `BbCCDdFFSSww` | Sponge `bbCCDDFFSSww` | Sponge `bbCCDdFFSSww` | 25% | 4 |
| 22 | Gold Dust | GOAL | Oak Log `BbCCddFFSSww` | Sponge `bbCCDdFFSSww` | Gold Dust `bbCCddFFSSww` | 25% | 4 |
| 23 | Silver Dust | H | Gunpowder `BBCCDDffssWW` | Sugar `bbCCDDFFssWW` | Sand `BbCCDDFfssWW` | 100% | 1 |
| 23 | Silver Dust | A | Sand `BbCCDDFfssWW` | Gunpowder `BBCCDDffssWW` | Gunpowder `BbCCDDffssWW` | 25% | 4 |
| 23 | Silver Dust | B | Sand `BbCCDDFfssWW` | Sugar `bbCCDDFFssWW` | Sugar `bbCCDDFfssWW` | 25% | 4 |
| 23 | Silver Dust | GOAL | Gunpowder `BbCCDDffssWW` | Sugar `bbCCDDFfssWW` | Silver Dust `bbCCDDffssWW` | 25% | 4 |
| 24 | Zinc Dust | H | Kelp `BBCCDDffSSww` | Sponge `bbCCDDFFSSww` | Water `BbCCDDFfSSww` | 100% | 1 |
| 24 | Zinc Dust | A | Water `BbCCDDFfSSww` | Kelp `BBCCDDffSSww` | Kelp `BbCCDDffSSww` | 25% | 4 |
| 24 | Zinc Dust | B | Water `BbCCDDFfSSww` | Sponge `bbCCDDFFSSww` | Sponge `bbCCDDFfSSww` | 25% | 4 |
| 24 | Zinc Dust | GOAL | Kelp `BbCCDDffSSww` | Sponge `bbCCDDFfSSww` | Zinc Dust `bbCCDDffSSww` | 25% | 4 |
| 25 | Cake | H | Slime `BBCCDDFFssww` | Sponge `bbCCDDFFSSww` | Water `BbCCDDFFSsww` | 100% | 1 |
| 25 | Cake | A | Water `BbCCDDFFSsww` | Slime `BBCCDDFFssww` | Slime `BbCCDDFFssww` | 25% | 4 |
| 25 | Cake | B | Water `BbCCDDFFSsww` | Sponge `bbCCDDFFSSww` | Sponge `bbCCDDFFSsww` | 25% | 4 |
| 25 | Cake | GOAL | Slime `BbCCDDFFssww` | Sponge `bbCCDDFFSsww` | Cake `bbCCDDFFssww` | 25% | 4 |
| 26 | Obsidian | H | Granite `BBCCddffSSWW` | Andesite `BBccDDffSSWW` | Flint `BBCcDdffSSWW` | 100% | 1 |
| 26 | Obsidian | A | Flint `BBCcDdffSSWW` | Granite `BBCCddffSSWW` | Granite `BBCcddffSSWW` | 25% | 4 |
| 26 | Obsidian | B | Flint `BBCcDdffSSWW` | Andesite `BBccDDffSSWW` | Andesite `BBccDdffSSWW` | 25% | 4 |
| 26 | Obsidian | GOAL | Granite `BBCcddffSSWW` | Andesite `BBccDdffSSWW` | Obsidian `BBccddffSSWW` | 25% | 4 |
| 27 | Copper Dust | H | Clay `BBCCddFFssWW` | Gravel `BBccDDFFssWW` | Sand `BBCcDdFFssWW` | 100% | 1 |
| 27 | Copper Dust | A | Sand `BBCcDdFFssWW` | Clay `BBCCddFFssWW` | Clay `BBCcddFFssWW` | 25% | 4 |
| 27 | Copper Dust | B | Sand `BBCcDdFFssWW` | Gravel `BBccDDFFssWW` | Gravel `BBccDdFFssWW` | 25% | 4 |
| 27 | Copper Dust | GOAL | Clay `BBCcddFFssWW` | Gravel `BBccDdFFssWW` | Copper Dust `BBccddFFssWW` | 25% | 4 |
| 28 | Magnesium Dust | H | Oak Log `BBCCddFFSSww` | Ice `BBccDDFFSSww` | Water `BBCcDdFFSSww` | 100% | 1 |
| 28 | Magnesium Dust | A | Water `BBCcDdFFSSww` | Oak Log `BBCCddFFSSww` | Oak Log `BBCcddFFSSww` | 25% | 4 |
| 28 | Magnesium Dust | B | Water `BBCcDdFFSSww` | Ice `BBccDDFFSSww` | Ice `BBccDdFFSSww` | 25% | 4 |
| 28 | Magnesium Dust | GOAL | Oak Log `BBCcddFFSSww` | Ice `BBccDdFFSSww` | Magnesium Dust `BBccddFFSSww` | 25% | 4 |
| 29 | Lava | H | Gunpowder `BBCCDDffssWW` | Gravel `BBccDDFFssWW` | Sand `BBCcDDFfssWW` | 100% | 1 |
| 29 | Lava | A | Sand `BBCcDDFfssWW` | Gunpowder `BBCCDDffssWW` | Gunpowder `BBCcDDffssWW` | 25% | 4 |
| 29 | Lava | B | Sand `BBCcDDFfssWW` | Gravel `BBccDDFFssWW` | Gravel `BBccDDFfssWW` | 25% | 4 |
| 29 | Lava | GOAL | Gunpowder `BBCcDDffssWW` | Gravel `BBccDDFfssWW` | Lava `BBccDDffssWW` | 25% | 4 |
| 30 | Tin Dust | H | Kelp `BBCCDDffSSww` | Ice `BBccDDFFSSww` | Water `BBCcDDFfSSww` | 100% | 1 |
| 30 | Tin Dust | A | Water `BBCcDDFfSSww` | Kelp `BBCCDDffSSww` | Kelp `BBCcDDffSSww` | 25% | 4 |
| 30 | Tin Dust | B | Water `BBCcDDFfSSww` | Ice `BBccDDFFSSww` | Ice `BBccDDFfSSww` | 25% | 4 |
| 30 | Tin Dust | GOAL | Kelp `BBCcDDffSSww` | Ice `BBccDDFfSSww` | Tin Dust `BBccDDffSSww` | 25% | 4 |
| 31 | Snowball | H | Slime `BBCCDDFFssww` | Ice `BBccDDFFSSww` | Water `BBCcDDFFSsww` | 100% | 1 |
| 31 | Snowball | A | Water `BBCcDDFFSsww` | Slime `BBCCDDFFssww` | Slime `BBCcDDFFssww` | 25% | 4 |
| 31 | Snowball | B | Water `BBCcDDFFSsww` | Ice `BBccDDFFSSww` | Ice `BBccDDFFSsww` | 25% | 4 |
| 31 | Snowball | GOAL | Slime `BBCcDDFFssww` | Ice `BBccDDFFSsww` | Snowball `BBccDDFFssww` | 25% | 4 |
| 32 | Redstone | H | Gunpowder `BBCCDDffssWW` | Clay `BBCCddFFssWW` | Sand `BBCCDdFfssWW` | 100% | 1 |
| 32 | Redstone | A | Sand `BBCCDdFfssWW` | Gunpowder `BBCCDDffssWW` | Gunpowder `BBCCDdffssWW` | 25% | 4 |
| 32 | Redstone | B | Sand `BBCCDdFfssWW` | Clay `BBCCddFFssWW` | Clay `BBCCddFfssWW` | 25% | 4 |
| 32 | Redstone | GOAL | Gunpowder `BBCCDdffssWW` | Clay `BBCCddFfssWW` | Redstone `BBCCddffssWW` | 25% | 4 |
| 33 | Cactus | H | Kelp `BBCCDDffSSww` | Oak Log `BBCCddFFSSww` | Water `BBCCDdFfSSww` | 100% | 1 |
| 33 | Cactus | A | Water `BBCCDdFfSSww` | Kelp `BBCCDDffSSww` | Kelp `BBCCDdffSSww` | 25% | 4 |
| 33 | Cactus | B | Water `BBCCDdFfSSww` | Oak Log `BBCCddFFSSww` | Oak Log `BBCCddFfSSww` | 25% | 4 |
| 33 | Cactus | GOAL | Kelp `BBCCDdffSSww` | Oak Log `BBCCddFfSSww` | Cactus `BBCCddffSSww` | 25% | 4 |
| 34 | Aluminum Dust | H | Slime `BBCCDDFFssww` | Oak Log `BBCCddFFSSww` | Water `BBCCDdFFSsww` | 100% | 1 |
| 34 | Aluminum Dust | A | Water `BBCCDdFFSsww` | Slime `BBCCDDFFssww` | Slime `BBCCDdFFssww` | 25% | 4 |
| 34 | Aluminum Dust | B | Water `BBCCDdFFSsww` | Oak Log `BBCCddFFSSww` | Oak Log `BBCCddFFSsww` | 25% | 4 |
| 34 | Aluminum Dust | GOAL | Slime `BBCCDdFFssww` | Oak Log `BBCCddFFSsww` | Aluminum Dust `BBCCddFFssww` | 25% | 4 |
| 35 | Lead Dust | H | Slime `BBCCDDFFssww` | Kelp `BBCCDDffSSww` | Water `BBCCDDFfSsww` | 100% | 1 |
| 35 | Lead Dust | A | Water `BBCCDDFfSsww` | Slime `BBCCDDFFssww` | Slime `BBCCDDFfssww` | 25% | 4 |
| 35 | Lead Dust | B | Water `BBCCDDFfSsww` | Kelp `BBCCDDffSSww` | Kelp `BBCCDDffSsww` | 25% | 4 |
| 35 | Lead Dust | GOAL | Slime `BBCCDDFfssww` | Kelp `BBCCDDffSsww` | Lead Dust `BBCCDDffssww` | 25% | 4 |
| 36 | Blackstone | H | Obsidian `BBccddffSSWW` | Iron `bbCCddffSSWW` | Granite `BbCcddffSSWW` | 100% | 1 |
| 36 | Blackstone | A | Granite `BbCcddffSSWW` | Obsidian `BBccddffSSWW` | Obsidian `BbccddffSSWW` | 25% | 4 |
| 36 | Blackstone | B | Granite `BbCcddffSSWW` | Iron `bbCCddffSSWW` | Iron `bbCcddffSSWW` | 25% | 4 |
| 36 | Blackstone | GOAL | Obsidian `BbccddffSSWW` | Iron `bbCcddffSSWW` | Blackstone `bbccddffSSWW` | 25% | 4 |
| 37 | Soul Soil | H | Copper Dust `BBccddFFssWW` | Iron Dust `bbCCddFFssWW` | Clay `BbCcddFFssWW` | 100% | 1 |
| 37 | Soul Soil | A | Clay `BbCcddFFssWW` | Copper Dust `BBccddFFssWW` | Copper Dust `BbccddFFssWW` | 25% | 4 |
| 37 | Soul Soil | B | Clay `BbCcddFFssWW` | Iron Dust `bbCCddFFssWW` | Iron Dust `bbCcddFFssWW` | 25% | 4 |
| 37 | Soul Soil | GOAL | Copper Dust `BbccddFFssWW` | Iron Dust `bbCcddFFssWW` | Soul Soil `bbccddFFssWW` | 25% | 4 |
| 38 | Shroomlight | H | Magnesium Dust `BBccddFFSSww` | Gold Dust `bbCCddFFSSww` | Oak Log `BbCcddFFSSww` | 100% | 1 |
| 38 | Shroomlight | A | Oak Log `BbCcddFFSSww` | Magnesium Dust `BBccddFFSSww` | Magnesium Dust `BbccddFFSSww` | 25% | 4 |
| 38 | Shroomlight | B | Oak Log `BbCcddFFSSww` | Gold Dust `bbCCddFFSSww` | Gold Dust `bbCcddFFSSww` | 25% | 4 |
| 38 | Shroomlight | GOAL | Magnesium Dust `BbccddFFSSww` | Gold Dust `bbCcddFFSSww` | Shroomlight `bbccddFFSSww` | 25% | 4 |
| 39 | Blaze Rod | H | Lava `BBccDDffssWW` | Silver Dust `bbCCDDffssWW` | Gunpowder `BbCcDDffssWW` | 100% | 1 |
| 39 | Blaze Rod | A | Gunpowder `BbCcDDffssWW` | Lava `BBccDDffssWW` | Lava `BbccDDffssWW` | 25% | 4 |
| 39 | Blaze Rod | B | Gunpowder `BbCcDDffssWW` | Silver Dust `bbCCDDffssWW` | Silver Dust `bbCcDDffssWW` | 25% | 4 |
| 39 | Blaze Rod | GOAL | Lava `BbccDDffssWW` | Silver Dust `bbCcDDffssWW` | Blaze Rod `bbccDDffssWW` | 25% | 4 |
| 40 | Nether Quartz | H | Tin Dust `BBccDDffSSww` | Zinc Dust `bbCCDDffSSww` | Kelp `BbCcDDffSSww` | 100% | 1 |
| 40 | Nether Quartz | A | Kelp `BbCcDDffSSww` | Tin Dust `BBccDDffSSww` | Tin Dust `BbccDDffSSww` | 25% | 4 |
| 40 | Nether Quartz | B | Kelp `BbCcDDffSSww` | Zinc Dust `bbCCDDffSSww` | Zinc Dust `bbCcDDffSSww` | 25% | 4 |
| 40 | Nether Quartz | GOAL | Tin Dust `BbccDDffSSww` | Zinc Dust `bbCcDDffSSww` | Nether Quartz `bbccDDffSSww` | 25% | 4 |
| 41 | Soul Sand | H | Snowball `BBccDDFFssww` | Cake `bbCCDDFFssww` | Slime `BbCcDDFFssww` | 100% | 1 |
| 41 | Soul Sand | A | Slime `BbCcDDFFssww` | Snowball `BBccDDFFssww` | Snowball `BbccDDFFssww` | 25% | 4 |
| 41 | Soul Sand | B | Slime `BbCcDDFFssww` | Cake `bbCCDDFFssww` | Cake `bbCcDDFFssww` | 25% | 4 |
| 41 | Soul Sand | GOAL | Snowball `BbccDDFFssww` | Cake `bbCcDDFFssww` | Soul Sand `bbccDDFFssww` | 25% | 4 |
| 42 | Ghast Tear | H | Redstone `BBCCddffssWW` | Silver Dust `bbCCDDffssWW` | Gunpowder `BbCCDdffssWW` | 100% | 1 |
| 42 | Ghast Tear | A | Gunpowder `BbCCDdffssWW` | Redstone `BBCCddffssWW` | Redstone `BbCCddffssWW` | 25% | 4 |
| 42 | Ghast Tear | B | Gunpowder `BbCCDdffssWW` | Silver Dust `bbCCDDffssWW` | Silver Dust `bbCCDdffssWW` | 25% | 4 |
| 42 | Ghast Tear | GOAL | Redstone `BbCCddffssWW` | Silver Dust `bbCCDdffssWW` | Ghast Tear `bbCCddffssWW` | 25% | 4 |
| 43 | Basalt | H | Cactus `BBCCddffSSww` | Zinc Dust `bbCCDDffSSww` | Kelp `BbCCDdffSSww` | 100% | 1 |
| 43 | Basalt | A | Kelp `BbCCDdffSSww` | Cactus `BBCCddffSSww` | Cactus `BbCCddffSSww` | 25% | 4 |
| 43 | Basalt | B | Kelp `BbCCDdffSSww` | Zinc Dust `bbCCDDffSSww` | Zinc Dust `bbCCDdffSSww` | 25% | 4 |
| 43 | Basalt | GOAL | Cactus `BbCCddffSSww` | Zinc Dust `bbCCDdffSSww` | Basalt `bbCCddffSSww` | 25% | 4 |
| 44 | Ender Pearl | H | Aluminum Dust `BBCCddFFssww` | Cake `bbCCDDFFssww` | Slime `BbCCDdFFssww` | 100% | 1 |
| 44 | Ender Pearl | A | Slime `BbCCDdFFssww` | Aluminum Dust `BBCCddFFssww` | Aluminum Dust `BbCCddFFssww` | 25% | 4 |
| 44 | Ender Pearl | B | Slime `BbCCDdFFssww` | Cake `bbCCDDFFssww` | Cake `bbCCDdFFssww` | 25% | 4 |
| 44 | Ender Pearl | GOAL | Aluminum Dust `BbCCddFFssww` | Cake `bbCCDdFFssww` | Ender Pearl `bbCCddFFssww` | 25% | 4 |
| 45 | Phantom Membrane | H | Lead Dust `BBCCDDffssww` | Cake `bbCCDDFFssww` | Slime `BbCCDDFfssww` | 100% | 1 |
| 45 | Phantom Membrane | A | Slime `BbCCDDFfssww` | Lead Dust `BBCCDDffssww` | Lead Dust `BbCCDDffssww` | 25% | 4 |
| 45 | Phantom Membrane | B | Slime `BbCCDDFfssww` | Cake `bbCCDDFFssww` | Cake `bbCCDDFfssww` | 25% | 4 |
| 45 | Phantom Membrane | GOAL | Lead Dust `BbCCDDffssww` | Cake `bbCCDDFfssww` | Phantom Membrane `bbCCDDffssww` | 25% | 4 |
| 46 | Sulfate | H | Redstone `BBCCddffssWW` | Lava `BBccDDffssWW` | Gunpowder `BBCcDdffssWW` | 100% | 1 |
| 46 | Sulfate | A | Gunpowder `BBCcDdffssWW` | Redstone `BBCCddffssWW` | Redstone `BBCcddffssWW` | 25% | 4 |
| 46 | Sulfate | B | Gunpowder `BBCcDdffssWW` | Lava `BBccDDffssWW` | Lava `BBccDdffssWW` | 25% | 4 |
| 46 | Sulfate | GOAL | Redstone `BBCcddffssWW` | Lava `BBccDdffssWW` | Sulfate `BBccddffssWW` | 25% | 4 |
| 47 | Crying Obsidian | H | Cactus `BBCCddffSSww` | Tin Dust `BBccDDffSSww` | Kelp `BBCcDdffSSww` | 100% | 1 |
| 47 | Crying Obsidian | A | Kelp `BBCcDdffSSww` | Cactus `BBCCddffSSww` | Cactus `BBCcddffSSww` | 25% | 4 |
| 47 | Crying Obsidian | B | Kelp `BBCcDdffSSww` | Tin Dust `BBccDDffSSww` | Tin Dust `BBccDdffSSww` | 25% | 4 |
| 47 | Crying Obsidian | GOAL | Cactus `BBCcddffSSww` | Tin Dust `BBccDdffSSww` | Crying Obsidian `BBccddffSSww` | 25% | 4 |
| 48 | Netherwart | H | Aluminum Dust `BBCCddFFssww` | Snowball `BBccDDFFssww` | Slime `BBCcDdFFssww` | 100% | 1 |
| 48 | Netherwart | A | Slime `BBCcDdFFssww` | Aluminum Dust `BBCCddFFssww` | Aluminum Dust `BBCcddFFssww` | 25% | 4 |
| 48 | Netherwart | B | Slime `BBCcDdFFssww` | Snowball `BBccDDFFssww` | Snowball `BBccDdFFssww` | 25% | 4 |
| 48 | Netherwart | GOAL | Aluminum Dust `BBCcddFFssww` | Snowball `BBccDdFFssww` | Netherwart `BBccddFFssww` | 25% | 4 |
| 49 | Magma Cream | H | Lead Dust `BBCCDDffssww` | Snowball `BBccDDFFssww` | Slime `BBCcDDFfssww` | 100% | 1 |
| 49 | Magma Cream | A | Slime `BBCcDDFfssww` | Lead Dust `BBCCDDffssww` | Lead Dust `BBCcDDffssww` | 25% | 4 |
| 49 | Magma Cream | B | Slime `BBCcDDFfssww` | Snowball `BBccDDFFssww` | Snowball `BBccDDFfssww` | 25% | 4 |
| 49 | Magma Cream | GOAL | Lead Dust `BBCcDDffssww` | Snowball `BBccDDFfssww` | Magma Cream `BBccDDffssww` | 25% | 4 |
| 50 | Glowstone Dust | H | Lead Dust `BBCCDDffssww` | Aluminum Dust `BBCCddFFssww` | Slime `BBCCDdFfssww` | 100% | 1 |
| 50 | Glowstone Dust | A | Slime `BBCCDdFfssww` | Lead Dust `BBCCDDffssww` | Lead Dust `BBCCDdffssww` | 25% | 4 |
| 50 | Glowstone Dust | B | Slime `BBCCDdFfssww` | Aluminum Dust `BBCCddFFssww` | Aluminum Dust `BBCCddFfssww` | 25% | 4 |
| 50 | Glowstone Dust | GOAL | Lead Dust `BBCCDdffssww` | Aluminum Dust `BBCCddFfssww` | Glowstone Dust `BBCCddffssww` | 25% | 4 |
| 51 | Diamond | H | Sulfate `BBccddffssWW` | Ghast Tear `bbCCddffssWW` | Redstone `BbCcddffssWW` | 100% | 1 |
| 51 | Diamond | A | Redstone `BbCcddffssWW` | Sulfate `BBccddffssWW` | Sulfate `BbccddffssWW` | 25% | 4 |
| 51 | Diamond | B | Redstone `BbCcddffssWW` | Ghast Tear `bbCCddffssWW` | Ghast Tear `bbCcddffssWW` | 25% | 4 |
| 51 | Diamond | GOAL | Sulfate `BbccddffssWW` | Ghast Tear `bbCcddffssWW` | Diamond `bbccddffssWW` | 25% | 4 |
| 52 | End Stone | H | Crying Obsidian `BBccddffSSww` | Basalt `bbCCddffSSww` | Cactus `BbCcddffSSww` | 100% | 1 |
| 52 | End Stone | A | Cactus `BbCcddffSSww` | Crying Obsidian `BBccddffSSww` | Crying Obsidian `BbccddffSSww` | 25% | 4 |
| 52 | End Stone | B | Cactus `BbCcddffSSww` | Basalt `bbCCddffSSww` | Basalt `bbCcddffSSww` | 25% | 4 |
| 52 | End Stone | GOAL | Crying Obsidian `BbccddffSSww` | Basalt `bbCcddffSSww` | End Stone `bbccddffSSww` | 25% | 4 |
| 53 | Prismarine Crystal | H | Netherwart `BBccddFFssww` | Ender Pearl `bbCCddFFssww` | Aluminum Dust `BbCcddFFssww` | 100% | 1 |
| 53 | Prismarine Crystal | A | Aluminum Dust `BbCcddFFssww` | Netherwart `BBccddFFssww` | Netherwart `BbccddFFssww` | 25% | 4 |
| 53 | Prismarine Crystal | B | Aluminum Dust `BbCcddFFssww` | Ender Pearl `bbCCddFFssww` | Ender Pearl `bbCcddFFssww` | 25% | 4 |
| 53 | Prismarine Crystal | GOAL | Netherwart `BbccddFFssww` | Ender Pearl `bbCcddFFssww` | Prismarine Crystal `bbccddFFssww` | 25% | 4 |
| 54 | Prismarine Shard | H | Magma Cream `BBccDDffssww` | Phantom Membrane `bbCCDDffssww` | Lead Dust `BbCcDDffssww` | 100% | 1 |
| 54 | Prismarine Shard | A | Lead Dust `BbCcDDffssww` | Magma Cream `BBccDDffssww` | Magma Cream `BbccDDffssww` | 25% | 4 |
| 54 | Prismarine Shard | B | Lead Dust `BbCcDDffssww` | Phantom Membrane `bbCCDDffssww` | Phantom Membrane `bbCcDDffssww` | 25% | 4 |
| 54 | Prismarine Shard | GOAL | Magma Cream `BbccDDffssww` | Phantom Membrane `bbCcDDffssww` | Prismarine Shard `bbccDDffssww` | 25% | 4 |
| 55 | XP | H | Glowstone Dust `BBCCddffssww` | Phantom Membrane `bbCCDDffssww` | Lead Dust `BbCCDdffssww` | 100% | 1 |
| 55 | XP | A | Lead Dust `BbCCDdffssww` | Glowstone Dust `BBCCddffssww` | Glowstone Dust `BbCCddffssww` | 25% | 4 |
| 55 | XP | B | Lead Dust `BbCCDdffssww` | Phantom Membrane `bbCCDDffssww` | Phantom Membrane `bbCCDdffssww` | 25% | 4 |
| 55 | XP | GOAL | Glowstone Dust `BbCCddffssww` | Phantom Membrane `bbCCDdffssww` | XP `bbCCddffssww` | 25% | 4 |
| 56 | Emerald | H | Glowstone Dust `BBCCddffssww` | Magma Cream `BBccDDffssww` | Lead Dust `BBCcDdffssww` | 100% | 1 |
| 56 | Emerald | A | Lead Dust `BBCcDdffssww` | Glowstone Dust `BBCCddffssww` | Glowstone Dust `BBCcddffssww` | 25% | 4 |
| 56 | Emerald | B | Lead Dust `BBCcDdffssww` | Magma Cream `BBccDDffssww` | Magma Cream `BBccDdffssww` | 25% | 4 |
| 56 | Emerald | GOAL | Glowstone Dust `BBCcddffssww` | Magma Cream `BBccDdffssww` | Emerald `BBccddffssww` | 25% | 4 |
| 57 | Netherite | H | Emerald `BBccddffssww` | XP `bbCCddffssww` | Glowstone Dust `BbCcddffssww` | 100% | 1 |
| 57 | Netherite | A | Glowstone Dust `BbCcddffssww` | Emerald `BBccddffssww` | Emerald `Bbccddffssww` | 25% | 4 |
| 57 | Netherite | B | Glowstone Dust `BbCcddffssww` | XP `bbCCddffssww` | XP `bbCcddffssww` | 25% | 4 |
| 57 | Netherite | GOAL | Emerald `Bbccddffssww` | XP `bbCcddffssww` | Netherite `bbccddffssww` | 25% | 4 |

### Byproducts and an alternative | خروجی‌های جانبی و مسیر جایگزین

**English:** In each H/A/B block, save H, A, B and any offspring carrying useful recessive or heterozygous genes. As a shorter alternative, produce two separate H birds from the original pure parents, then breed H × H for the exact pure goal: 6.25% per birth, averaging 16 attempts. Including the two guaranteed H births gives 18 expected births, compared with 13 for the listed H/A/B path, before any byproduct savings.

**فارسی:** در هر بلوک H/A/B، واسطه‌ها و جوجه‌های حامل آلل‌های مغلوب یا ناخالص مفید را نگه دارید. راه کوتاه‌تر این است که از دو والد خالص اولیه دو مرغ H مجزا بسازید و H × H را جفت کنید؛ احتمال هدف خالص در هر تولد ۶٫۲۵٪ و میانگین ۱۶ تولد است. با احتساب ساخت دو H، میانگین کل ۱۸ تولد است، در برابر ۱۳ تولد برای مسیر H/A/B جدول، پیش از صرفه‌جویی ناشی از خروجی‌های جانبی.

## All 64 chicken types | فهرست ۶۴ نوع مرغ

**Tier 0:** Feather

**Tier 1:** Bone, Cobblestone, Dirt, Flint, Sand, Water

**Tier 2:** Coal, String, Leather, Sugar, Sponge, Diorite, Andesite, Gravel, Ice, Granite, Clay, Oak Log, Gunpowder, Kelp, Slime

**Tier 3:** Gold, Netherrack, Glass, Lapis, Iron, Iron Dust, Gold Dust, Silver Dust, Zinc Dust, Cake, Obsidian, Copper Dust, Magnesium Dust, Lava, Tin Dust, Snowball, Redstone, Cactus, Aluminum Dust, Lead Dust

**Tier 4:** Blackstone, Soul Soil, Shroomlight, Blaze Rod, Nether Quartz, Soul Sand, Ghast Tear, Basalt, Ender Pearl, Phantom Membrane, Sulfate, Crying Obsidian, Netherwart, Magma Cream, Glowstone Dust

**Tier 5:** Diamond, End Stone, Prismarine Crystal, Prismarine Shard, XP, Emerald

**Tier 6:** Netherite

---

Guide prepared by **[Mr.Hidden](https://github.com/Hamid1021)**.
