
# Background
Modeling units

# Example Cases
While most of these methods seem relatively straightforward, some special considerations should be done in order to create the best possible training datasets for the models. Here are a few examples case studies.

## Simple Point Overlap
Tagging point data to the reaches may be the simplest case as the point is typically in or outside reach/catchment.
![](https://farm5.staticflickr.com/4245/34825027176_2ce0b49266_b_d.jpg)

## Line or Polygon Overlap
Much like points, lines and polygon source feeatures are just based on the overlap
![](https://farm5.staticflickr.com/4269/34701616802_9449fc3f62_b_d.jpg)


![](https://farm5.staticflickr.com/4248/34701617852_5bd49dd8cb_b_d.jpg)
However, note that in the northern part of this occurence, there is a slight overlap of the polygon with the next upstream stream reach (9052079). In the strictest sense,...  However, this can be left up to the best judgement of an aquatic ecologist.

## Multiple intersecting tributaries
Some cases can be a little more complex, such as this occurrence of a freshwater mussel that is mapped in the mainstem of a creek, but a small side tributary intersects the occurrence:
![](https://farm5.staticflickr.com/4245/34021282834_c63b032974_b_d.jpg)
In this case, we can make the assumption that the mussel only occurs in the larger mainstem of French Creek and likely doesn't occur in the much smaller, and very likely less suitable, tributary.  Therefore, for the purposes of identifying reaches to tag as overlapping with the occurrences, reaches 9050009 and 9050027 should be tagged as present, and reach 9050007 should be considered not present. However, if reach 9050007 was a larger stream that is known or possibly considered suitable habitat, it should be included in the training data.

# Recommended GIS Methods
