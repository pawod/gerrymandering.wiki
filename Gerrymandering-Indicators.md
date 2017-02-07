# Compactness

Is a measure to describe the quality of a district. In general there are three major types of compactness:

- those that measure the dispersion of the district from its center
- those that measure some form of boundary complexity
- and those that are based on population and population density


## Measures

**distance to district center**

"*Across all districts and all people, the best district map is the one where people have the lowest average distance to the center of their district.*"

**district perimeter/area**

The very simplest metrics for compactness simply measure the length and width of the district as compared to that of a circle or rectangle of the same area. There are several variations on this method, but they are all fairly crude.

"*It's possible this would be a good measure of district quality. The best district by this measure would be a circle. This would certainly achieve non-gerrymandering. Depending on how the blocks fall it could potentially have a deceptively long jagged perimeter like a coastline. This might accidentally disqualify an otherwise compact district because of a fluke of the mapmaker's pen. Perhaps I'll leave this as an exercise to another interested party, then we can compare results and debate about who has the better map.*"


**district convex-hull area / precise area**

"*I'm putting this here partially as a reminder to do this because I think it's neat. The idea is to find the convex-hull of a district (imagine snapping a rubber band around it which just runs along the outermost points, bridging over places where the district bends inwards) then measure either the land area ratio or the population covered ratio of the convex-hull region to the district's region. This measure should do a good job of finding if a district improperly skips over some region of importance. On the other hand I can imagine an argument that in some cases a donut district is proper, to represent a city with the inner district and the outlying areas with a different district.*"

## Alternate Measures

**Area Momentum**

An alternate method of computing dispersion is by computing the moment of inertia of the area of the district. The concept is borrowed from physics, in which rotating bodies have a moment of inertia that defines how their mass is distributed: a bicycle wheel has a higher moment of inertia than a ball of the same mass because its mass is further from its axis, and thus the wheel is more inclined to keep rotating once started. The moment of area simply assumes that the district has equal “mass” everywhere, and is defined as

$$ I = \int \int (x-x_0)^2 + (y-y_0)^2 dx ~ dy $$

where $(x_0, y_0)$ is the center of mass of the district (weighted by area, [see this thread for more info](http://math.stackexchange.com/questions/3177/why-doesnt-a-simple-mean-give-the-position-of-a-centroid-in-a-polygon)). More dispersed districts
have higher moments of inertia, because the average square distance of a point in the district
to the center is larger. In order to ensure that the metric does not depend on the size of the
state, and to make it range from $0$ to $1$ with $0$ being the least compact, we in fact use the
measure 

$$A / \sqrt{2 \pi I}~.$$

These dispersion measures capture well the extent to which a district is spread out more than necessary: barbell- and snake-shaped districts score poorly. However, districts with very complex boundaries aiming to pick up exactly the voters who will advantage one party can still be fairly concentrated close to their centers. The usual way to measure this is the perimeter. In order to account for the varying sizes of districts and states, one can compare the perimeter to that of a circle of the same area, by using the metric 

$$ 4 \pi A/P^2.$$

**Population Momentum**

Lastly, since ultimately it is not the geography that matters, but the people that live in it, we can modify some of these metrics to take into account population. Instead of computing the area-weighted moment of inertia, one can compute the population-weighted moment of inertia, using the population as the analogy of “mass”. Formally, the moment of population is defined as

$$ I_P = \int \int ((x-x_0)^2 + (y-y_0)^2) p ~ dx ~ dy~.$$

where $p$ is the population density and $(x_0,y_0)$ is the center of mass of the district, now weighted by population. In practice, since we do not know the location of each individual in the district, we may simply assume that each person lives at the center of the census tabulation block in which they were counted. Then the formula becomes

$$ I_P = \sum_b ((x_b-x_0)^2 + (y_b-y_0)^2) P_b$$

where the sum is taken over census tabulation blocks $b$, with $(xb,yb)$ the center of mass (weighted by area) of the census block, and $P_b$ its population. In order to make the metric less dependent on population, we can use the metric 

$$AP_d/(2 \pi I_P ) .$$

This does not necessarily normalize the metric to be between $0$ and $1$, but at least makes it independent of the total area and total population.

**Convex Hull Area**

One can compare the district's area the area of its convex hull.

**Convex Hull Population Momentum**

The ratio of district population to population inside the convex hull of the district.

# Plan Symmetry

A given plan has symmetry if “similarly-situated parties are treated equally”, thus expecting that an even split in votes across two parties would have an even split in seats. A lack of symmetry could have a discriminatory impact on voters.


# Vote Efficiency

Is a way to quantify partisan symmetry and partisan gerrymandering. It is a measure of how well a given vote applied towards improving political representation. In the case that a voter’s desired candidate wins, any vote beyond what is necessary to win (in the simple case, 50% + 1 vote) is wasted. In the case when a voter’s desired candidate loses, all votes for the losing candidate are wasted. Redistricting plans seeking a partisan bias will lead to fewer wasted votes for the favored party, while increasing wasted votes for the disadvantaged party.

This measure of voter efficiency will only analyze two-party, single-winner elections. Thus, for a given party $p$, their opposing party $o$ and a given district $i$, the number of wasted votes if party $p$ wins $(V_p > V_o)$ is given by

$$ V_{wpi} = V_{pi} - \frac{V_{pi} + V_{oi}}{2} $$

as all votes beyond 50% are wasted. Otherwise, if party $p$ loses the district, then

$$ V_{wpi} = V_{pi} $$

as all votes that do not go towards electing a candidate are wasted.

While this calculates the wasted votes for an individual district, vote efficiency is calculated at the aggregate state level. The vote efficiency $V_{Ep}$ for party $p$ is then calculated as follows:

$$ V_{Ep} = \frac{\sum \limits_{i=1}^n (V_{wpi} - V_{woi})}{\sum \limits_{i=1}^n (V_{pi} - V_{oi})} .$$

Here $V_{pi} + V_{oi}$ should remain constant, as the size of any district in a given state cannot vary significantly, thus requiring equality. Under this assumption, where the total votes in any given district are constant at $V_t = V_{pi} + V_{oi}$, and party $p$ wins $m$ of $n$ seats, the above equation simplifies to:

$$V_{Ep} = \left(\frac{m}{n} - 0.5 \right) - 2 * \left( \frac{\sum \limits^n V_{pi}}{\sum \limits^n V_t} - 0.5 \right) .$$

The first term,  $m −0.5$  represents the “seat share” or the proportion of seats that $n$ were won by party $p$ in excess (or deficient) of half the seats. The second term represents the “vote share” or the proportion of the vote that was won by party $p$ in excess of half. The $0.5$ adjustment terms are there so that a positive $V_{Ep}$ indicates that the given party has an advantage due to partisan gerrymandering and a disadvantage with a negative $V_{Ep}$. Furthermore, it represents the proportion of seats lost due to this disadvantage.

# References

- http://bdistricting.com/about.html#compact
- http://www.redistrictingthenation.com/glossary.aspx
- https://github.com/benjaminjkraft/gerrymandering/blob/master/paper.pdf