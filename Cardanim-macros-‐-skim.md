* Parameters:
  * `type = 'skim'`
  * `<card layer>` TABLE _Optional_:
    * `include` SEQUENCE of COORDs/RECTs
    * `exclude` SEQUENCE of COORDs/RECTs _Optional_
    * `timing` TABLE of INTEGERs _Optional_
    * `is_periodic` BOOLEAN  _Optional_ default = false
    * `direction` SEQUENCE is `{STRING, STRING, STRING}` _Optional_ default = `{"r", "f", "f"}`

```lua
{
  pos = {
    include     = {},
    exclude     = {},
    timing      = {},
    is_periodic = false,
    direction   = {"r", "f", "f"}
  },
}
```

The "Skim" macro generates frame sequences by "skimming" through the atlas row-wise or column-wise, with options to explicitly include and exclude specific areas on the atlas. Timings can also be specified.

# COORDs and RECTs
A COORD is a TABLE with keys `x` and `y`. These coordinates correspond to points/sprites on an atlas, hence they are 0-indexed.

A RECT is an extension of COORDs; it is a TABLE with keys `x1`, `x2`, `y1`, and `y2`, which correspond to the point/sprite corners of a rectangle on an atlas. RECTs are automatically evaluated by the Skim macro, so the only thing that needs to be inputted in `include` and `exclude` is a TABLE, not an Object.

A RECT a shorthand for a list of COORDs. For example, the RECT `{x1=2, x2=3, y1=4, y2=5}` is equivalent to the sequence of COORDs `{x=2,y=4}, {x=3, y=4}, {x=2, y=5}, {x=3, y=5}`.

Below is an example of the COORD `{x=0,y=1}` and the RECT `{x1=2,x2=3,y1=1,y2=2}`.

![A mock atlas with card selected at x=0,y=1, and a region selected from x=2 to 3, and y=1 to 2.](assets/DIAGRAM%20coord%20vs%20rect.png)

# Direction
The direction SEQUENCE contains three STRINGs:
* The first corresponds to the _group type_. It accepts the values `row` or `col`, and throws an error for any other value. This determines whether the macro skims through the active area (see next section) row-wise or column-wise.
* The second corresponds to the _group iteration direction_. It accepts the values `forward` or `backward`, and throws an error for any other value. This determines the order in which rows/columns are iterated through.
* The third corresponds to the _group sub-iteration direction_. It accepts the values `forward` or `backward`, and throws an error for any other value. This determines the order in which the sprites in each row/columns are iterated through.

The values `row`, `col`, `forward`, and `backward` can be shorthanded to use the first letter of each string (i.e. `r`, `c`, `f`, `b`).

![Examples of group type, group iteration direction, and group sub-iteration direction.](assets/DIAGRAM%20direction%20example.png)

# Active area
The active area refers to the collection of sprites in the atlas that contribute to the animation of a layer. Smaller areas can be added to the total active area by defining COORDs and RECTs with `include={}`, and removed from the total active area by defining COORDs and RECTs with `exclude={}`.

Consider the following visualization. Here,
* A has `include={{x1=0,x2=3,y1=0,y2=2}}, exclude={{x=0,y=0},{x1=1,x2=3,y1=2,y2=2}}`.
* B has `include={{x1=1,x2=3,y1=0,y2=1},{x=0,y=2}}, exclude={{x=2,y=0},{x=3,y=1}}`.

SEQ then describes how these active areas are skimmed through (assuming `direction={"r","f","f"}`).

![Examples of adding to and removing from the active area of two different atlases.](assets/DIAGRAM%20active%20area%20example.png)

# Timing and periodicity
`timing` is a TABLE whose integer values correspond to the parameter `t` in the frame of the same index. Each value in `timing` corresponds to frames in the final generated sequence (i.e. after skimming through the active area). `timing` can either be:
* An INTEGER SEQUENCE (`{1,2,3,4,5,...}`)
* An INTEGER non-SEQUENCE (`{[1]=5,[8]=2}`), in which case nils default to `1`. (Remember, Lua is 1-indexed!)

If the length of `timing` is not equal to the number of frames, all frames after the highest index in `timing` will default to `t=1`.

If `is_periodic` is true, rather than the above being the case, timings will repeat after the highest index in `timimg`.

> Hint: To slow the entire animation by some factor, a shorthand are the parameters `timing={n}, is_periodic=true`, where `n` is the factor to slow down by. This effectively sets `t=n` for all frames automatically.

## Examples
All following examples assume the following frame sequence:
```lua
{
  { x=1, y=1 },
  { x=2, y=1 },
  { x=3, y=1 },
  { x=1, y=2 },
  { x=2, y=2 },
  { x=3, y=2 },
}
```

<table>
<!--------------------->
<tr>
<th>

`timing`</th>
<th>

`timing` with defaults</th>
<th>

`is_periodic`</th>
<th>

Frame sequence</th>
</tr>
<!--------------------->
<tr>
<td>

`{1,2,3,4,5,6}`</td>
<td>

`{1,2,3,4,5,6}`</td>
<td>

`false`</td>
<td>

```lua
{
  { x=1, y=1, t=1 },
  { x=2, y=1, t=2 },
  { x=3, y=1, t=3 },
  { x=1, y=2, t=4 },
  { x=2, y=2, t=5 },
  { x=3, y=2, t=6 },
}
```
</td>
</tr>
<!--------------------->
<tr>
<td>

`{1,2,3}`</td>
<td>

`{1,2,3}`</td>
<td>

`false`</td>
<td>

```lua
{
  { x=1, y=1, t=1 },
  { x=2, y=1, t=2 },
  { x=3, y=1, t=3 },
  { x=1, y=2, t=1 },
  { x=2, y=2, t=1 },
  { x=3, y=2, t=1 },
}
```
</td>
</tr>
<!--------------------->
<tr>
<td>

`{1,2,3}`</td>
<td>

`{1,2,3}`</td>
<td>

`true`</td>
<td>

```lua
{
  { x=1, y=1, t=1 },
  { x=2, y=1, t=2 },
  { x=3, y=1, t=3 },
  { x=1, y=2, t=1 },
  { x=2, y=2, t=2 },
  { x=3, y=2, t=3 },
}
```
</td>
</tr>
<!--------------------->
<tr>
<td>

`{4,2}`</td>
<td>

`{4,2}`</td>
<td>

`false`</td>
<td>

```lua
{
  { x=1, y=1, t=4 },
  { x=2, y=1, t=2 },
  { x=3, y=1, t=1 },
  { x=1, y=2, t=1 },
  { x=2, y=2, t=1 },
  { x=3, y=2, t=1 },
}
```
</td>
</tr>
<!--------------------->
<tr>
<td>

`{4,2}`</td>
<td>

`{4,2}`</td>
<td>

`true`</td>
<td>

```lua
{
  { x=1, y=1, t=4 },
  { x=2, y=1, t=2 },
  { x=3, y=1, t=4 },
  { x=1, y=2, t=2 },
  { x=2, y=2, t=4 },
  { x=3, y=2, t=2 },
}
```
</td>
</tr>
<!--------------------->
<tr>
<td>

`{[3]=5}`</td>
<td>

`{1,1,5}`</td>
<td>

`false`</td>
<td>

```lua
{
  { x=1, y=1, t=1 },
  { x=2, y=1, t=1 },
  { x=3, y=1, t=5 },
  { x=1, y=2, t=1 },
  { x=2, y=2, t=1 },
  { x=3, y=2, t=1 },
}
```
</td>
</tr>
<!--------------------->
<tr>
<td>

`{[3]=5}`</td>
<td>

`{1,1,5}`</td>
<td>

`true`</td>
<td>

```lua
{
  { x=1, y=1, t=1 },
  { x=2, y=1, t=1 },
  { x=3, y=1, t=5 },
  { x=1, y=2, t=1 },
  { x=2, y=2, t=1 },
  { x=3, y=2, t=5 },
}
```
</td>
</tr>
<!--------------------->
<tr>
<td>

`{[7]=5}`</td>
<td>

`{1,1,1,1,1,1,5}`</td>
<td>

`false`</td>
<td>

```lua
{
  { x=1, y=1, t=1 },
  { x=2, y=1, t=1 },
  { x=3, y=1, t=1 },
  { x=1, y=2, t=1 },
  { x=2, y=2, t=1 },
  { x=3, y=2, t=1 },
}
```
</td>
</tr>
<!--------------------->
</table>