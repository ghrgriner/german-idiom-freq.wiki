Table 1 below shows the distribution of the estimated corpus frequency for the 
idioms. For example, there are 9 idioms that appear in the corpus more than
(an estimated) 1024 times.

**Table 1: Number of Idioms With Given Frequency or Estimated Frequency in Corpus**
|8192-16383|1|1|1|1|
|1024-2047|8|9|8|9|
|512-1023|13|22|13|22|
|256-511|21|43|18|40|
|128-255|39|82|38|78|
|64-127|95|177|89|167|
|32-63|116|293|104|271|
|16-31|149|442|143|414|
|8-15|216|658|199|613|
|4-7|291|949|264|877|
|2-3|336|1285|304|1181|
|1|412|1697|376|1557|
|0|1527|3224|1230|2787|
|Total|3224||2787||

|Estimated Frequency in Corpus|Count|Cumulative Count|Main Form Count [a]|Main Form Cumulative Count [a]|
|:----:|----:|---:|---:|---:|
|8192-16383|1|1|1|1|
|1024-2047|8|9|8|9|
|512-1023|13|22|13|22|
|256-511|21|43|18|40|
|128-255|39|82|38|78|
|64-127|95|177|89|167|
|32-63|116|293|104|271|
|16-31|149|442|143|414|
|8-15|216|658|199|613|
|4-7|291|949|264|877|
|2-3|336|1285|304|1181|
|1|412|1697|376|1557|
|0|1527|3224|1230|2787|
|Total|3224||2787||

[a] Excludes idioms that are close variants of other idioms in the list. That is, this counts idioms where `main_form=='' or main_form=headword`.


Listing 1 below shows the top 50 idioms by descending estimated frequency.
It is derived by sorting the file in the `output/` folder by descending `n_final`.
The 'Source' column in the table is not in the output file but is derived from
the `link_de` and `link_en` columns in this file and therefore indicates whether
the given idiom was in the idiom category in the German-language Wiktionary (`de`),
the English-language Wiktionary (`en`) or both (`de+en`).

The regular expression groups (`re1` field) used to generate the automated counts
are not shown in this listing for space reasons. Note that in some cases these
regular expression groups are more restrictive than shown by the headword. For
example, for the headword 'handeln', the actual search is meant to capture some
variant of 'es handelt sich um etwas'. The search for the headword 'möglich' is
meant to capture some variant of 'alle(s) möglich- [Plural Noun]'.

See the repository [README](https://github.com/ghrgriner/german-idiom-freq) for documentation on the fields
listed and the limitations of the approach to estimating the idiom frequency.

**Listing 1: Top-50 Idioms By Descending Estimated Frequency (`n_final`)**
|`headword`|Source|`n_final`|`n_manual_cmt`|`main_form`|
|:---------|:----:|--------:|:-------------|:----------|
|handeln|en|15645|=50/50*15645||
|in der Lage sein|de|2026|||
|ums Leben kommen|de|1987|||
|etwas ins Leben rufen|de|1916|||
|gar nicht|de|1571|||
|im Laufe der Zeit|de|1561|||
|in Kraft treten|de|1514|||
|eine Rolle spielen|de|1496||eine Rolle spielen|
|gedacht sein|de|1038|=49/50*1059||
|ein wenig|de|864|||
|im Namen|de|837||im Namen|
|sich geschlagen geben|en|825|||
|auf Anhieb|de|797|||
|verantwortlich zeichnen|de|754|||
|in Frage kommen|de|745|||
|in Zukunft|en|654|||
|Aufsehen erregen|de|633|||
|mit sich bringen|en|633|=49/50*646; since the only (English-language Wiktionary) definition of 'mit sich bringen' is idiomatic, we have only checked in the review whether 'mit sich' is the object of 'bringen'||
|an der Ecke|en|549|||
|mit Abstand|de|542|||
|etwas rückgängig machen|de|534|||
|etwas außer Dienst stellen|de|513|||
|keine Rolle spielen|de+en|510||eine Rolle spielen|
|nach sich ziehen|de|474|||
|jemandem zur Seite stehen|en|449|||
|Fuß fassen|de|444|||
|einer Sache Rechnung tragen|en|421|||
|sie alle haben|en|390|||
|zur Welt bringen|de|389|||
|sich das Leben nehmen|de|360|||
|etwas in Angriff nehmen|de|356|||
|in Betracht kommen|en|345||in Betracht ziehen|
|näher|en|323|=3/50*5386||
|in Betracht ziehen|de+en|316||in Betracht ziehen|
|von vornherein|de|286||von vornherein|
|etwas in Brand setzen|de|279||etwas in Brand setzen|
|etwas in Kauf nehmen|de|275||etwas in Kauf nehmen|
|in Kauf nehmen|de+en|275||etwas in Kauf nehmen|
|als ob|de|273|||
|bei jemandem sein|en|259|0/200*103743 found, so assume 0.5 matches||
|jemanden unter Druck setzen|de|258|||
|möglich|en|257|||
|zu Tode kommen|de+en|257|||
|den Tod finden|de|249|||
|im Spiel sein|de|246|||
|zum Vorschein kommen|de|241||zum Vorschein kommen|
|Anteil nehmen|en|226|||
|in Ungnade fallen|en|219|||
|auf jeden Fall|de|215|||
|rund um die Uhr|en|209|||
