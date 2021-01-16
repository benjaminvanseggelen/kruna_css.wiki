The grid system is similar to what is commonly seen in frameworks such as Bootstrap. However, Kruna.css uses the CSS grid instead of Flexbox. Keep this in mind for compatibility reasons.
Every grid is divided in 12 columns. If a different number is needed, follow the `Installation for Development` steps.
The gutter width for columns is 15 pixels by default.

Like any modern framework, there are responsive breakpoints, dependent on the width of the device. These are as follows:

| Category         | xs          | sm          | md          | lg          | xl          |
| :-----------     | ----------- | ----------- | ----------- | ----------- | ----------- |
| Min screen width | 480px       | 768px       | 992px       | 1200px      | 1400px      |
| .container width | 100%        | 700px       | 900px       | 1000px      | 1200px      |

A grid can be defined using `.grid`. The direct children of the grid have to be grid elements. These can be defined as `.grid-item-{breakpoint}-{column-width}`. `.grid-item-xs` does not need to be used if any other breakpoint is used already. See the following example:

```
<div class="container">
    <div class="grid">
        <div class="grid-item-lg-4">
            This column will take up 1/3 of the grid, except below screen-width: 1200px, then it will take up 100%.
        </div>
        <div class="grid-item-sm-4 grid-item-lg-8">
            This column will take up 2/3 of the grid, except below screen-width: 1200px, then it will take up 1/3. Below 768px it will take up 100%.
        </div>
    </div>
</div>
```

---

There are also a few utility classes related to `justify-items` and `align-items` to align grid items horizontally and vertically, respectively. These are:
* `.grid-h-start = justify-items: start`
* `.grid-h-center = justify-items: center`
* `.grid-h-end = justify-items: end`
* `.grid-v-start = align-items: start`
* `.grid-v-center = align-items: center`
* `.grid-v-end = align-items: end`

These can be used on the `.grid`, like so:
```
<div class="grid grid-h-center grid-v-end">
    <div class="grid-item-lg-4">
    </div>
    <div class="grid-item-sm-4 grid-item-lg-8">
    </div>
</div>
```

See the [demos's](https://github.com/benjaminvanseggelen/kruna_css/tree/master/demo) for more examples.