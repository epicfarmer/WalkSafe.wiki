##Links
#Algorithms
Mapping algorithms:
For large maps, use a combination of A* and reach:
http://research.microsoft.com/en-us/news/features/shortestpath-070709.aspx
http://www.avglab.com/andrew/pub/alenex06.pdf

Better Landmarks within Reach
Andrew V. Goldberg, Haim Kaplan, and Renato F. Werneck
June 2007

Probability Distribution Fitting
http://nowak.ece.wisc.edu/SLT09.html

http://www.ncbi.nlm.nih.gov/pubmed/9222792
http://www.ams.org/journals/bull/2008-45-01/S0273-0979-07-01191-3/


###Basic Plan:
##Figure out what crime looks like
#Approach 1
1. Get x,y,t for all incidents of particular types of crime.
2. Look at persistance structure over space/time.
3. Using these, determine crime hotspots, and the way that crime moves out of those hotspots

#Approach 2
1. Get x,y,t for all incidents of particular types of crime.
2. Using SLT, try and estimate the set of "high crime" (probability of crime > threshold)
3. Do this for several values of threshold, to get a crime map.
##Use crime data to determine walking path
#Approach 1
1. Start with graph of walkable paths in baltimore
2. Remove edges from graph if they pass through 'high crime' areas
3. Using remaining edges, find shortest path.
--This approach will always produce safe paths, but may take a long time and may not get you to where you are going
#Approach 2
1. Start with graph of walkable paths in baltimore
2. Weight distances based on amount of expected crime along path
3. Using modified weights, find shortest distance.

--This approach will always produce a path, but might take an unsafe route if no others are available.
##Modifications?
#Can we learn how to weight the distances? (seems unlikely)
#Can we combine level set estimation and topology in some way (unknown)