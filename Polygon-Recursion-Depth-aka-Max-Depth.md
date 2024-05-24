In order to draw unique, randomized patterns, **camogen for PHP** uses a single "seed" polygon that fills the entire drawing area as its initial starting point and then splits this polygon into two new polygons (A and B). Each of these new polygons are then split into two more new polygons, and the process continues until the user-specified maximum recursion depth has been reached or the new polygons are smaller than the user-specified minimum polygon size. The polygons are split at a randomized distance along each side, which means that the same starting parameters will normally result in different designs.

The `max_depth` parameter can be used in conjunction with the `polygon_size` parameter to create different pattern sizes:

`'polygon_size' => 400`

<img src="https://github.com/gammalogic/camogen-php/assets/28597602/8b00e19d-3315-4564-9d48-792e3f46296a" width="350" height="350" alt="Maximum recursion depth example (polygon size 400)" />

`'polygon_size' => 150`

<img src="https://github.com/gammalogic/camogen-php/assets/28597602/24ad96a9-c147-4187-b9da-9376ea832d5e" width="350" height="350" alt="Maximum recursion depth example (polygon size 150)" />

As shown in the above examples, setting the maximum recursion depth above 15 would not have much effect (except for very large images) because by that point all of the new polygons will generally be smaller than the minimum polygon size.