We want to limit the vision of agents within line of sight not blocked by obstacles.

![swarm-rs-raycast](https://user-images.githubusercontent.com/2798715/222954920-7d557eb9-7398-4385-8e19-94d6719131e4.gif)

However, we want to calculate it _very quickly_, because we are going to simulate hundreds of agents at the same time.

# References

These are great articles:

* Line of sight raycasting: https://www.redblobgames.com/articles/visibility/
* Bresenham vs. Raycasting: https://samdriver.xyz/article/line-of-sight-on-grid

# Raycasting issue

The very first idea I came up with is to cast rays to the circle with the radius equal to vision range.
The pixels along the ray would be marked visible if the ray didn't hit an obstacle until that point.
We can iterate points to cast rays to by [Midpoint circle algorithm](https://en.wikipedia.org/wiki/Midpoint_circle_algorithm) very quickly.

However, as you can see in the image below, not all pixels are marked visible (light blue).

![image](https://user-images.githubusercontent.com/2798715/222955745-7861b8a2-2a4d-4afe-bf46-1b612b167d4e.png)

BTW, I found a cool optical illusion when 2 entities are close together.
All rays are straight lines, but they look curved!

![image](https://user-images.githubusercontent.com/2798715/222955997-ea22b900-d248-4bd9-b65c-625f18fb97b3.png)

Raycasting actually uses linear interpolation to pick pixels along the way.
It does not necessary fill the space inside circle.
It is more visible if we plot the actual trajectory of the ray rounded to pixels.

![image](https://user-images.githubusercontent.com/2798715/222941621-26d2a892-de1c-4622-8fc1-fe6580feb457.png)

Also, we have a lot of duplicate checks. In the visualization below, pink circles represent duplicate checks of visible points. The circles' area are proportional to the number of checks.

![image](https://user-images.githubusercontent.com/2798715/222941953-a1edc930-9c17-479a-8d70-561d2bdb86ad.png)

![image](https://user-images.githubusercontent.com/2798715/222942090-d12b515d-4199-4aa4-a021-0796788be250.png)

## Solution 1: Ignore line of sight

One obvious way to work around this is to ignore the blockage of vision and refresh every pixel inside vision range. This would certainly work without the issues above, but it looks _less cool_.

![image](https://user-images.githubusercontent.com/2798715/222942226-2f58e605-34ab-48a1-b8d7-7b68b6d82ede.png)

But it is extremely fast, since it only checks Euclidean distance.
With 15 pixels radius vision, it takes 2.6 microseconds to update for each entity.

![image](https://user-images.githubusercontent.com/2798715/222950347-22e02e36-c8b4-421d-8438-7420cc90ef1a.png)


## Solution 2: Use graph search algorithm

An observation is that an obstacle pixel occludes all pixels behind it.
We can utilize this fact by skipping raycasting behind obstacles.
In order to do so, we need to know which pixel is in front of it.
It is not cheap to find out, because essentially you need to try casting a ray to find it.
But it is static information, so it can be cached to a shared table.

![image](https://user-images.githubusercontent.com/2798715/222945982-9269ba63-d14f-4768-960e-7febe06eae91.png)

## Solution 3: Use inverse lookup table for accurate raycasting

Solution 2 works fine, but it's not very accurate, because it only incorporates effects of rays with multiple of 45 degrees.

What we can do instead is cast rays to each pixel in the range, but it would require a lot of computation.
So we can introduce a reverse map of ray casting, i.e. a table of pixels that would be occluded if the pixel was an obstacle.
This table can be cached for all entities having the same visibility distance.

It is difficult to visualize, but below is a plot of this reverse map that is used to put flags to invisible pixels.

![image](https://user-images.githubusercontent.com/2798715/222951664-12e711a5-92c4-4174-a373-808c4ffd97e8.png)

It is reasonably fast, although not as fast as ignoring line of sight. It takes about 80 microseconds per entity.

![image](https://user-images.githubusercontent.com/2798715/222950586-94be3e0b-ee6c-4936-b91f-58879e2028cc.png)


## Optimization: cache last visibility map if the position is the same

We can further optimize the algorithm by caching the last used visibility map.
Agents move between pixels only so often, so just using the map from previous frame will reduce the computation.

Now it takes 10 microseconds per entity.

![image](https://user-images.githubusercontent.com/2798715/222954990-839ab270-b8bb-44ce-8b79-150c4e616706.png)

