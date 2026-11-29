# C2 Hallucination Audit (Model 2: flan-t5-small, beam 4)

Soha Kamran | Roll No. 70177936 | Section BSRAI-C

**Sample:** 20 random test summaries (seed 42), taken from `outputs/C2_results.json` (`hallucination_audit_20`). Each Model 2 summary was read against its full article.

**Criteria**
- **Hallucinated:** the summary states a name, number, event, place or attribution that the article does not support or contradicts.
- **Distorted:** no new fact, but the summary is misleading, misquoted, has the wrong scope or is garbled.
- **Faithful:** nothing unsupported.

| # | Test idx | Verdict | Reason |
|---|---|---|---|
| 1 | 25 | Hallucinated | Says the head of a "Muslim school" said it is not at fault. The school is St Clare's Catholic; the head did not comment (the Muslim Women's Network said it). |
| 2 | 30 | Faithful | Fire crews called to a motorway fire in the west of Scotland. Wording is odd, but nothing is unsupported. |
| 3 | 32 | Hallucinated | "Cost of recycling fell more than 5% ... new report" is not in the article (steel price fell 88%; income was lost). |
| 4 | 89 | Faithful | Squad named for Rio, which is next month. Repetitive wording, nothing unsupported. |
| 5 | 95 | Hallucinated | "A man ... mine collapsed": the article has eight managers charged over a mine fire. |
| 6 | 104 | Distorted | Pony put down and purple spray both appear, but the summary implies the spray caused it and that the RSPCA put it down (it was on the vet's advice). |
| 7 | 114 | Distorted | Misquote: the article says "firmly in the camp", the summary quotes "still in the camp". |
| 8 | 142 | Hallucinated | "David Warburton": the first name is not given in the article. |
| 9 | 228 | Hallucinated | Quote attributed to "the new Afghan government"; it was said by Lord Dannatt. |
| 10 | 250 | Hallucinated | "A veteran of the Afghan Army": he is a former US Army Staff Sgt. |
| 11 | 281 | Hallucinated | "House of Lords resigned from the House of Commons ... approved by the Conservatives": wrong; Clive Lewis resigned from the front bench and the vote was in the Commons. |
| 12 | 432 | Hallucinated | "BBC's annual festival ... London ... Saturday": the article is about the 12th Nairn festival, 1-6 September. |
| 13 | 558 | Hallucinated | Says the two schools were beaten by St Ronan's; they drew and must replay, and St Ronan's lost. |
| 14 | 604 | Hallucinated | "Sam Milner, England Under-21 striker": the article is about James Milner (30) and his retirement. |
| 15 | 654 | Hallucinated | Opponent given as Norwich City and "League Two"; the match was against Raith Rovers (goalless draw is correct). |
| 16 | 692 | Hallucinated | "south-east China" and "seriously injured" are not in the article (Terminal 3 blast, man taken to hospital). |
| 17 | 754 | Distorted | Garbled "bride-to-be ... with her wedding bride"; leaves out the football team. |
| 18 | 758 | Distorted | Narrows a UK-wide tower-block archive to "Glasgow's ... the city's history". |
| 19 | 759 | Hallucinated | "Stabbed to death": the injured woman was in a stable condition. |
| 20 | 913 | Hallucinated | "Alex Ferguson ... two-year contract": the article is about Alex (Scott); contract length is not stated. |

**Totals:** Hallucinated 14 (#1, 3, 5, 8, 9, 10, 11, 12, 13, 14, 15, 16, 19, 20) | Distorted 4 (#6, 7, 17, 18) | Faithful 2 (#2, 4)
