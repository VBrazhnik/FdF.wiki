There are **true** isometric projection and **2:1** isometric projection.

**True** isometric projection uses a 30° angle (0.523599 rad).

**2:1** isometric projection uses a 26.57° angle (0.46373398 rad).

![isometric_projections](https://github.com/VBrazhnik/FdF/blob/master/images/isometric_projections.svg)

[Source of information](http://vectips.com/tutorials/isometric-infographic-vectors/)

Code for transforming:

```c
static void iso(int *x, int *y, int z)
{
    int previous_x;
    int previous_y;

    previous_x = *x;
    previous_y = *y;
    *x = (previous_x - previous_y) * cos(0.523599);
    *y = -z + (previous_x + previous_y) * sin(0.523599);
}

t_point project(t_point p, t_fdf *fdf)
{
// ...
    if (fdf->camera->projection == ISO)
        iso(&p.x, &p.y, p.z);
// ...
}
```

[Source of information](https://www.kirupa.com/developer/actionscript/isometric_transforms.htm)