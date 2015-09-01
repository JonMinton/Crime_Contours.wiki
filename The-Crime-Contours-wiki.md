# Preamble

This wiki contains material that Ben Matthews and Jon Minton have produced as preparatory material for an academic paper exploring trends in conviction rates in Scotland since 1989. The paper applies a data visualisation method and conceptual approach from demography, Lexis surface visualisation, to conviction rate data in order to better understand age, period and cohort effects within the data, and to investigate the persistence, or otherwise of the Age-crime curve, one of the longest established empirical 'facts' in criminology. 


# Abstract
...

# Introduction
...

# Methods 
...
## Lexis surfaces

![Lexis surface example](https://raw.githubusercontent.com/JonMinton/Crime_Contours/master/figures/lexis_plot_illustration.png)

The figure above illustrates how to distinguish between age, period and cohort effects within a Lexis surface. With year running across the horizontal axis, and age in years running across the vertical axis, the thick vertical red lines indicate each year from 1990 to 2010 at five year increments, the thinner green line indicates the ages from 20 to 60 years at five year increments, and the dashed lines indicate a range of birth cohorts, each also separated by five years. Period effects are therefore identifiable as changes in the surface of cells when viewing the image from left to right or right to left, age effects as changes in the surface when viewing bottom to top or top to bottom, and cohort effects are changes which occur primarily along the diagonal lines with the gradient indicated by the dashed blue lines. 


# Results
...

![Relative age crime curve](https://raw.githubusercontent.com/JonMinton/Crime_Contours/master/figures/relative_agecrime.png)

This figure shows how the relationship between age and propensity be convicted of a crime for each year from 1989 to 2012, normalised by the maximum conviction rate. 

We can see from this figure that the peak age of committing a crime has been remarkably consistent for both genders, and that the age crime curve has a qualitatively similar shape for both sexes. However, there is evidence that it has shifted to older ages since 2005. 


![Age facets](https://raw.githubusercontent.com/JonMinton/Crime_Contours/master/figures/age_facets.png)

This figure shows how conviction rates for each single age from 16 to 35 years has changed for males and females since 1989. 

This figure shows both the stark differences in conviction rates between males and females, and also that the majority of the crime drop has been in ages that had the greatest propensity to be convicted. We can also see that the decline in age-specific conviction rates has been greatest in the years after 2006, although also appears to have been declining throughout the period over which data are available. 


![Age sections](https://raw.githubusercontent.com/JonMinton/Crime_Contours/master/figures/age_sections.png)

This figure shows the relationship between age and conviction rate in each year from 1989 to 2012, with the conviction rates for males and females presented on the same scale. 

This figure makes clear the differences in conviction rates between males and females, with males having a much increased conviction rate at all ages. It also shows, more clearly for males than females, that the peak age of conviction has been in the late teenage years, in particular the ages of 17 and 18 years. It also shows how the scale of the curve has been reducing over time, even though the shape of the curve has been relatively consistent over time, except during the final few years, when it has become qualititatively flatter in appearance. This impression, of increased flatness, is confirmed statistically by calculating the kurtosis of the male and female curves for each of these years. **Ben to summarise changes in kurtosis scores**

![cohort sub sections](https://raw.githubusercontent.com/JonMinton/Crime_Contours/master/figures/cohort_sub_section.png)

This figure shows the relationship between age and conviction rate, for males and females on the same scale, for a range of birth cohorts. Differences between this figure and the figure presenting the age-crime curve in different years can help to identify the possible presence of cohort effects within the data. Of course given that the earliest available data is for the year 1989 the conviction rates during earlier ages for older cohorts is not available, and given the data does not extent into the future the conviction rates for older ages in more recent birth cohorts cannot be known. 

The age-conviction curves for many of these birth cohorts have 'kinked' appearance, in particular for birth cohorts in the second row down (1966 to 1971). For each of these cohorts the conviction rate falls with age, until a particular age is reached, after which conviction rates appear to flatten rather than continue to decline. For some birth cohorts, in particular the 1970 and 1971 birth cohorts, conviction rates even appear to increase slightly with age, increasing slightly after the age of 30 years from the 1970 cohort and 29 years for the 1971 cohort. 

If we look carefully at the position of the 'kinks' on each of these facets, however, we see that it has been moving back, from older ages to younger ages, by one year per year,for each birth cohort: this suggests that a period effect rather than a cohort effect is responsible for the changes, with much more rapid declines in age-specific conviction rates after a particular year than before that period. Given the 'kink' occurs at age 30 years for the 1970 birth cohort, this suggests the year 2000 marked a change in age specific conviction rate propensities at many ages. 

From the birth cohorts beginning 1981 onwards, the facets suggest that age-specific conviction rates may have stabilised, peaking for males at the age of 18, then dropping almost linearly with age. For females conviction rates appear to fall with age.


![contour plot](https://raw.githubusercontent.com/JonMinton/Crime_Contours/master/figures/all_scot_younger.png)

The above figure is a shaded contour plot showing the age specific conviction rates for each single age from 16 to 60 years, and each gear from 1989 to 2012. The shades indicate each of the individual age, year and sex specific conviction rates, and contour lines link together positions across the Lexis surface of equal height. The contour lines are labelled with their corresponding values, allowing for quantitative comparisons to be made. 

Some important things to note about the figure are as follows:

* If there were no differences between the sexes in terms of age-specific conviction propensity, both the female and male subfigures would look similar. Instead we see that the female Lexis surface has a lighter shade and fewer contour lines, indicating much lower conviction rates. The contour lines are positioned at the same values for both sub-figures. We can see that these range from 0.005 to 0.010 for females, and from 0.005 to 0.100 for males, meaning that the peak age specific conviction rates for males are much higher than for females. The greatest contour line shown for males occurs for 18 year olds in 1991, and is labelled 0.100. The corresponding cell for females does not have a labelled contour running through it, but is a much lighter shade of grey. We know from the contours present on both subfigures that the age-specific conviction rate for 18 year old females in 1992 was slightly greater than 0.010, but not greater than 0.015, the next-highest contour line, which in the male subfigure runs horizontally at around the age of 42. The contour lines therefore indicate to us that ratio of male to female conviction rates for 18 year olds in 1998 was around eight to ten males per female. 
* We can also use the contour lines to estimate the age that male conviction rates are approximately equal to particular female conviction rates. For example, we can see that 20 year old females in 1990 had a conviction rate of around 0.010, as the contour line with this label runs through this cell. We can now look to the male subfigure, and to the column of cells at the year 1990, and see that 0.010 contour line cuts across this year at around the ages of 48 to 49 years, indicating that 20 year old females and 48 year old females had approximately the same conviction rate in 1990. Similarly, we can see that the conviction rate for females aged 35 years had conviction rate of 0.005 in 1995, and that in the same year this was equivalent to the male conviction rate at about the age of 56 years. 
* If, after differences in sex have been considered, the only remaining determinant of conviction rates were age, then each of the contour lines within each of the subfigures would run horizontally across the two Lexis surfaces. This would mean that, in each year, the age-specific conviction rates of each gender does not change. We can see that the contour lines were broadly horizontal until around the year 2000, after which the contour lines begin to move upwards, at least for males aged in their early twenties and above for males, and from around the age of twenty and above for females. At peak conviction rate ages, and beginning from around the year 1997, we can also see some 'chevron-like' pattern of contour lines in the male subfigure, with 'chevrons' concentrated around the age of 18 years pointing rightwards. This indicates that the conviction rates associated with this peak conviction rate age reduced, however the peak age of conviction did not change. (If the 'chevrons' were pointing slightly upwards then this would indicate a trend towards older ages being the peak age of conviction.) 
* After around the year 2006 another concentration of 'chevrons' is apparent around the age of 18 years for males, indicating another reduction in the conviction rates at this age. Unlike the previous series of chevrons, the contour lines to the right of this chevron both become less concentrated, and start to tend upwards slightly. This indicates that, following a further rapid reduction in conviction rates, the peak age of conviction began to increase slightly, and became more flattened rather than localised to one or two single years of age. This is consistent with reduced kurtosis in the age distribution of conviction rates in any given year, as discussed elsewhere (_link to be provided at end_). 
* Although the years 2006 to 2008 marked a reduction in the conviction rates at the peak ages of conviction, it also seems to have marked an end to the reduction in age-specific conviction rates at older ages. This is evident by noting that a number of the contour lines for males, such as the lines labelled 0.025, 0.030, and 0.035, all tend upwards, to higher ages, during the period 2000 to 2005, then become either horizontal, or begin to dip downwards, from 2006 onwards. This suggests that 2006 marked the end of one particular positive trend in conviction rates in Scotland, a reduction in conviction rates at older ages, as well as the start of another positive trend, a rapid reduction in mortality rates at the peak ages of conviction. 










# Discussion

