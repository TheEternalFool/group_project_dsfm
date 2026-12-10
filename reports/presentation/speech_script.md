# Presentation script: What's in a Name?

One presenter. About 1,206 words: roughly 8.6 minutes at a calm pace (140 words per minute), within the 10-minute limit. Target times per slide add up to 9 min 40 s.

The same text is in the speaker notes of `final_AJ_presentation.pptx` (PowerPoint: View → Presenter View).

## Slide 1: What's in a Name?  ·  ~40 s  (at 0:00)

Hello, and welcome to our presentation for Group AJ. Our project is called “What's in a Name?”. A first name is one of the few personal details recorded almost everywhere, so researchers and companies often use names as data, to guess someone's sex, age or background. In the next few minutes I will show how reliable that really is, using more than a century of American baby-name records, along three dimensions: time, place and recorded sex.

## Slide 2: Names are data, but how reliable?  ·  ~50 s  (at 0:40)

Why does this matter? When a database does not record sex or age, a first name is often used as a stand-in. That only works if the link between a name and what it signals stays stable. Names are also a rare window on culture: parents choose them freely, and the records go back to 1880. So we asked three questions. First, time: do names follow typical popularity life cycles, and does their spelling reveal when they were popular? Second, place: do states have their own naming profiles, and have they become more similar? And third, sex: how stable is the link between a name and the recorded sex of the babies who receive it?

## Slide 3: 146 years of US Social Security records  ·  ~50 s  (at 1:30)

Our data come from the US Social Security Administration: 2.2 million national rows from 1880 to 2025, and 6.7 million state rows for the fifty states and DC since 1910. Each row is a name, a recorded sex, a year and a count. Three caveats shape everything that follows. A name is only published if at least five babies received it, so rare names are understated. Coverage is incomplete before 1937, so we read the early years with care. And “girls” and “boys” here mean the sex recorded on the application: our results describe groups, never individuals.

## Slide 4: The top ten names now cover one baby in ten  ·  ~45 s  (at 2:20)

Let's start with time. For each state, sex and year, we measured the share of babies who received one of the ten most common names, and took the median across states. In 1950, 28 percent of girls and 36 percent of boys received a top-ten name. Today it is about one baby in ten. Naming has become far more diverse, in line with earlier work by Twenge and colleagues. That raises a natural question: if names are more varied, do they also come and go faster?

## Slide 5: Three life cycles, and fads are winning  ·  ~60 s  (at 3:05)

To answer it, we took the 815 name-and-sex series that became popular, and aligned each popularity curve on its peak year, from twenty years before to twenty years after. K-means clustering finds three shapes, shown on the left: classics, which stay near their peak for decades; names that rise quickly and fade slowly; and fads, which spike and disappear. On the right, you can see that the mix has changed dramatically. Classics were 82 percent of names peaking before 1925, but only 20 percent of those peaking after 1975. This echoes Berger and Le Mens: names adopted quickly are abandoned quickly. The clusters summarise a continuum rather than natural types, but the decline of classics holds for every selection of names we tried, and with a different clustering method.

## Slide 6: Spelling reveals a name's era  ·  ~55 s  (at 4:05)

Spelling fashions change too: for instance, boys' names ending in “n” have become far more common. So we asked whether the letters of a name reveal when it was popular. We trained a ridge regression on letter patterns of up to four characters, and tested it on names it had never seen. It predicts a name's average birth year with an error of about 14 years, against 21 years using only sex and the final letter. Endings such as “-ssie” and “-nnie” point to the early twentieth century, while patterns such as “x” or “hud” point to recent names. When we checked the model's residuals, we found that predictions are pulled towards the middle, and that errors range from 10 to 22 years depending on the period. So spelling carries real information, but only a rough estimate of age.

## Slide 7: States converged, mostly before 1985  ·  ~50 s  (at 5:00)

Now, place. Every five years, we compared each state's name distribution with the rest of the country, using the Jensen–Shannon distance on the hundred most common names, where zero means identical. Small states look different partly by chance, so we subtracted the distance expected from chance alone. The result: states converged strongly. The median distance fell by 43 percent between 1940 and 1985, and has drifted only slightly lower since. This holds without the correction, and among the twenty largest states. But converging does not mean becoming identical.

## Slide 8: A moderate regional structure persists  ·  ~60 s  (at 5:50)

To look for regions, we compared every pair of states in each decade and grouped similar ones with hierarchical clustering. DC and Hawaii are so distinctive that we analysed them separately. Three patterns stand out. First, the core South, from Alabama to Tennessee, stays in the same group in every decade for a century. Second, other regions change partners: in the 1930s the Northeast grouped with the Midwest and West, while in the 2010s it groups with the Southwest, Florida and Virginia. Third, the structure is moderate: the silhouette scores are low, so we see a continuum rather than sharp blocks, and we only interpret patterns that recur. This matches Barucca and colleagues, who found a shift from a north–south to a coast–centre division.

## Slide 9: Names move from boys to girls, rarely back  ·  ~65 s  (at 6:50)

Finally, recorded sex. For each common name, we compared its female share in its first common decade with the years 2016 to 2025. Ninety-two percent of names keep the same association. But among the large shifts, 28 went from boys to girls, such as Taylor, Morgan or Riley, and only two went the other way. A binomial test gives a p-value below 0.001, and the imbalance holds under all nine threshold combinations we tried. Clustering whole trajectories adds a nuance: about as many names drift towards boys as towards girls, but only the moves towards girls become complete switches. Meanwhile, on the right, the share of babies with a gender-mixed name has risen to a record of about six percent. So both views in the literature hold: complete switches are asymmetric, as Lieberson argued, while mixed names persist, as Seguin found.

## Slide 10: How far can we trust these results?  ·  ~45 s  (at 7:55)

Several of our steps involve judgement, so we tested how much our conclusions depend on them. The k-means groups are stable when refitted on bootstrap samples, and the decline of classics holds for four selections of names and with a different clustering method. Convergence holds without the size correction. The regional groups partly depend on the linkage rule, which is why we only interpret recurring patterns. The asymmetry in name–sex shifts holds for all nine definitions. And we checked the regression's assumptions through its residuals.

## Slide 11: Names are useful, but drifting, signals  ·  ~50 s  (at 8:40)

To conclude: names are useful signals, but they drift. For age, spelling dates a name to within about fourteen years, and shorter life cycles make such guesses rougher over time. For place, states have converged, yet regional differences remain, especially in the South. For sex, most names keep their association, but switches go towards girls, and gender-mixed names are at a record high. Our work has limits: we only see published counts, we describe groups rather than individuals, and choices such as the number of clusters involve judgement. Natural next steps would be adding Census data to explain the regional groups, and phonetic features to the spelling model.

## Slide 12: References and code  ·  ~10 s  (at 9:30)

Thank you for watching. Our full report and all the code are available in the repository shown here.
