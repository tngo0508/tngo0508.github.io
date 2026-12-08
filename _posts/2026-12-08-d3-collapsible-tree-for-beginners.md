---
layout: single
title: "D3.js for Beginners: Build a Collapsible Tree View Step by Step"
excerpt: "Learn D3.js from zero by building one thing: a tree view where you click a node to collapse or expand it. Selections, data joins, hierarchies, layouts, and transitions, one small step at a time."
date: 2026-12-08
show_date: true
toc: true
toc_label: "D3 Collapsible Tree"
classes: wide
tags:
  - JavaScript
  - D3.js
  - Data Visualization
  - SVG
  - Frontend
---

This post teaches D3.js by building one thing: a **collapsible tree view**. Click a node and its children fold away; click again and they come back.

Here is the finished result. It's live, so click the circles:

<iframe src="/assets/demos/d3-collapsible-tree.html" title="D3 collapsible tree demo" width="100%" height="450" style="border: 1px solid #ddd; border-radius: 6px;" loading="lazy"></iframe>

A filled circle means "this folder has hidden children". A white circle is either open or a plain file.

You need basic HTML and JavaScript (variables, functions, arrays, objects, arrow functions). You do **not** need to know SVG or D3. Everything here uses **D3 version 7** and was tested in Chrome with D3 7.9.2.

---

## 1. What D3 Actually Is

Most beginners expect D3 to be a chart library where you call `drawTree(data)`. It isn't. D3 has no "tree chart" function.

D3 is a toolbox with small tools that you combine:

| Tool | What it does | We use it for |
|---|---|---|
| **Selections** | Find elements on the page and change them | Creating circles, lines, and text |
| **Data joins** | Create one element per item in your data | One circle per tree node |
| **Hierarchy** | Turn nested data into a tree D3 can walk | Understanding parent/child |
| **Layouts** | Calculate *where* things go (just numbers) | An x and y for every node |
| **Shapes** | Turn numbers into SVG path strings | The curved lines between nodes |
| **Transitions** | Animate a change over time | The smooth collapse |

The big idea: **D3 calculates, and you draw.** The tree layout doesn't draw anything. It only tells you "this node belongs at x = 3.5, y = 170". Putting a circle there is your job.

We'll draw with **SVG**, which is HTML's cousin for shapes. You only need five SVG elements:

| Element | Draws |
|---|---|
| `<svg>` | The canvas that holds everything |
| `<circle>` | A circle (`cx`, `cy` = center, `r` = radius) |
| `<text>` | A label |
| `<path>` | Any line or curve, described by its `d` attribute |
| `<g>` | Nothing by itself. It's a group, like a `<div>` for SVG |

---

## 2. Step 1: Set Up and Draw One Circle

You don't need Node.js, npm, or a build tool. Create a file called `tree.html` and paste this in:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>My first D3 page</title>
</head>
<body>
  <svg id="chart" width="400" height="120"></svg>

  <script src="https://cdn.jsdelivr.net/npm/d3@7"></script>
  <script>
    const svg = d3.select("#chart");

    svg.append("circle")
      .attr("cx", 60)
      .attr("cy", 60)
      .attr("r", 30)
      .attr("fill", "steelblue");
  </script>
</body>
</html>
```

Double-click the file to open it in your browser. You should see one blue circle.

What happened, line by line:

- The first `<script>` loads D3 from a CDN. After it, a global variable named `d3` exists.
- `d3.select("#chart")` finds the element with `id="chart"`. It takes a CSS selector, like `document.querySelector`. The result is called a **selection**.
- `.append("circle")` creates a `<circle>` inside it and returns a selection of that new circle.
- `.attr(name, value)` sets an attribute. Each `.attr` returns the same selection, so you can **chain** them.

Right-click the circle and choose **Inspect**. You'll see D3 wrote plain SVG into the page:

```html
<circle cx="60" cy="60" r="30" fill="steelblue"></circle>
```

That's the first lesson: D3 doesn't have its own drawing surface. It edits the page's elements, and you can always inspect what it made.

---

## 3. Step 2: The Data Join

Drawing one circle by hand is not the point. D3's core skill is: **"here is an array, give me one element per item."**

Replace the code in your second `<script>` with this:

```js
const svg = d3.select("#chart");

const numbers = [10, 20, 30, 40];

svg.selectAll("circle")
  .data(numbers)
  .join("circle")
  .attr("cx", (d, i) => 50 + i * 90)
  .attr("cy", 60)
  .attr("r", d => d)
  .attr("fill", "steelblue");
```

You get four circles, each bigger than the last. Read the chain as one sentence:

| Code | Meaning |
|---|---|
| `svg.selectAll("circle")` | "I'm talking about the circles in this SVG" (there are none yet, and that's fine) |
| `.data(numbers)` | "There should be one for each item in this array" |
| `.join("circle")` | "Make it so: add missing ones, remove extra ones" |
| `.attr("r", d => d)` | "Set each one's radius from its own data item" |

Two things to remember from this step:

1. When you pass a **function** to `.attr`, D3 calls it once per element. `d` is that element's data item (the **datum**), and `i` is its index.
2. `.join()` keeps the page in sync with the data. If you run the same code again with `[40, 15]`, D3 removes two circles and updates the other two. I checked: the radii go from `10,20,30,40` to `40,15`.

Point 2 is the whole secret of the collapsible tree. Collapsing a node just means "the data now has fewer nodes", and the join removes the extra circles for you.

---

## 4. Step 3: Describe the Tree and Hand It to D3

A tree is nested data. Each item has a `name` and, if it's a folder, a `children` array. We'll use a small project folder:

```js
const data = {
  name: "my-website",
  children: [
    {
      name: "src",
      children: [
        {
          name: "components",
          children: [
            { name: "Header.js" },
            { name: "Footer.js" },
            { name: "TreeView.js" }
          ]
        },
        {
          name: "pages",
          children: [{ name: "index.js" }, { name: "about.js" }]
        },
        { name: "app.js" }
      ]
    },
    {
      name: "public",
      children: [{ name: "index.html" }, { name: "favicon.ico" }]
    },
    { name: "tests", children: [{ name: "app.test.js" }] },
    { name: "package.json" },
    { name: "README.md" }
  ]
};
```

Now give it to `d3.hierarchy`:

```js
const root = d3.hierarchy(data);
```

`d3.hierarchy` wraps every item in a **node** object. Your original object is kept in `node.data`, and D3 adds useful properties around it:

| Property | Meaning | Value for `root` |
|---|---|---|
| `node.data` | Your original object | `{ name: "my-website", ... }` |
| `node.depth` | How many levels below the root | `0` |
| `node.height` | How many levels are below this node | `3` |
| `node.parent` | The parent node (`null` for the root) | `null` |
| `node.children` | Array of child **nodes** (missing for a file) | 5 nodes |

And two methods you'll use constantly:

```js
root.descendants(); // flat array of every node:  17 nodes
root.links();       // flat array of every parent-child pair: 16 links
```

Each link is an object shaped like `{ source: parentNode, target: childNode }`. The first one is `my-website -> src`.

Why do flat arrays matter? Because of Step 2. The data join wants an **array**: `descendants()` becomes the circles, `links()` becomes the lines.

A common beginner bug: the name is at `d.data.name`, not `d.name`. `d` is D3's node; `d.data` is your object.
{: .notice--warning}

---

## 5. Step 4: Ask the Layout Where Everything Goes

Our nodes know their parents, but not their positions. Right after `d3.hierarchy`, `root.x` and `root.y` are both `undefined`.

A **layout** fills them in:

```js
const rowHeight = 28;  // vertical space for each node
const colWidth = 170;  // horizontal space for each level

const treeLayout = d3.tree().nodeSize([rowHeight, colWidth]);

treeLayout(root);
```

After that last line, every node has an `x` and a `y`:

```text
my-website   x = 0       y = 0
src          x = -129.5  y = 170
public       x = 3.5     y = 170
tests        x = 73.5    y = 170
package.json x = 101.5   y = 170
README.md    x = 129.5   y = 170
```

Look closely, because two things here confuse everyone:

**1. `x` and `y` look swapped.** `d3.tree` was designed for top-to-bottom trees, where `x` spreads siblings sideways and `y` is the depth. We want a left-to-right tree, so we simply use them the other way around when drawing:

- `d.y` is the **horizontal** position (the level: 0, 170, 340...)
- `d.x` is the **vertical** position (the row)

Every time you see `translate(${d.y},${d.x})` later, this is why.

**2. Some `x` values are negative.** With `nodeSize`, the root sits at `x = 0` and its children spread above (negative) and below (positive). We'll handle that with the SVG `viewBox` in the next step.

Why `nodeSize` and not `size`? `d3.tree().size([h, w])` squeezes the tree into a fixed box. `nodeSize` gives every node a fixed amount of room instead, so the tree grows and shrinks as nodes open and close. That's what a collapsible tree needs.

---

## 6. Step 5: Draw the Static Tree

Time to draw. Replace your whole `tree.html` with this, keeping the `data` object from Step 3 where the comment says so:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>D3 Collapsible Tree</title>
  <style>
    body { font-family: system-ui, sans-serif; margin: 16px; background: #fff; color: #222; }
    .link { fill: none; stroke: #b8c0cc; stroke-width: 1.5px; }
    .node circle { stroke: #3b6fb6; stroke-width: 1.5px; }
    .node text { font-size: 13px; paint-order: stroke; stroke: #fff; stroke-width: 3px; }
    .node--folder { cursor: pointer; }
  </style>
</head>
<body>
  <svg id="tree"></svg>

  <script src="https://cdn.jsdelivr.net/npm/d3@7"></script>
  <script>
    const data = { /* ...the object from Step 3... */ };

    const width = 760;
    const margin = { top: 20, right: 20, bottom: 20, left: 90 };
    const rowHeight = 28;  // vertical space for each node
    const colWidth = 170;  // horizontal space for each level

    const root = d3.hierarchy(data);
    const treeLayout = d3.tree().nodeSize([rowHeight, colWidth]);
    const linkPath = d3.linkHorizontal().x(d => d.y).y(d => d.x);

    const svg = d3.select("#tree").attr("width", width);
    const gLink = svg.append("g");
    const gNode = svg.append("g");

    treeLayout(root);

    // Find the highest (minX) and lowest (maxX) node so the SVG is tall enough.
    let minX = Infinity;
    let maxX = -Infinity;
    root.each(d => {
      if (d.x < minX) minX = d.x;
      if (d.x > maxX) maxX = d.x;
    });
    const height = maxX - minX + margin.top + margin.bottom;

    svg
      .attr("height", height)
      .attr("viewBox", [-margin.left, minX - margin.top, width, height]);

    // Links: one <path> per parent-child pair.
    gLink.selectAll("path")
      .data(root.links())
      .join("path")
      .attr("class", "link")
      .attr("d", linkPath);

    // Nodes: one <g> per node, holding a circle and a label.
    const node = gNode.selectAll("g")
      .data(root.descendants())
      .join("g")
      .attr("class", "node")
      .attr("transform", d => `translate(${d.y},${d.x})`);

    node.append("circle")
      .attr("r", 5)
      .attr("fill", "#fff");

    node.append("text")
      .attr("dy", "0.32em")
      .attr("x", d => (d.children ? -10 : 10))
      .attr("text-anchor", d => (d.children ? "end" : "start"))
      .text(d => d.data.name);
  </script>
</body>
</html>
```

Reload, and you should see this:

![A static left-to-right tree drawn with D3, showing my-website with its folders and files](/assets/images/2026-12-08-d3-static-tree.png)

It doesn't collapse yet, but all the hard drawing is done. The new pieces:

**Two groups, links first.** SVG paints in document order, so later elements cover earlier ones. Creating `gLink` before `gNode` puts the lines *behind* the circles.

**The `viewBox` is a camera.** `viewBox = [left, top, width, height]` says which part of the drawing to show. Our tree has negative `x` values, so we point the camera's top edge at `minX - margin.top` instead of 0. The negative left edge (`-margin.left`) leaves room for the root's label.

**`d3.linkHorizontal()` makes the curves.** It's a function that takes a link (`{ source, target }`) and returns a path string. We tell it how to read positions with `.x(d => d.y).y(d => d.x)`, the same swap as before. For the first link it returns:

```text
M0,0C85,0,85,-129.5,170,-129.5
```

You never need to read that. It just goes into the path's `d` attribute.

**Each node is a `<g>` moved into place.** Instead of positioning the circle and the text separately, we move the group with `transform: translate(...)`, and everything inside moves with it. That's why the circle needs no `cx`/`cy`: it sits at the group's origin.

**Labels go left for folders and right for files.** `d.children ? -10 : 10` puts the text on the side away from the outgoing lines, and `text-anchor` picks which end of the text sticks to that point.

`.link { fill: none; }` in the CSS is not optional. SVG paths are filled black by default, and without it your curves turn into black blobs.
{: .notice--warning}

---

## 7. Step 6: Make It Collapse

Here is the entire trick, and it's smaller than you'd guess:

> **`descendants()` and `links()` only follow `node.children`. If you set `node.children = null`, D3 forgets everything below that node.**

So to collapse a node, we hide its children from D3. To expand it, we give them back. We just need somewhere to keep them in the meantime. The convention is a property named `_children`:

```js
d._children = d.children;   // backup, never changes
d.children = null;          // collapse
d.children = d._children;   // expand
```

I tried it on our tree. Collapsing `src` makes `root.descendants().length` drop from **17 to 9**, and when you run the layout again, the remaining nodes get new, tighter positions.

That gives us the recipe for every click:

1. Flip `d.children` on the clicked node.
2. Run the layout again.
3. Run the data joins again.

Steps 2 and 3 are code we already wrote. We just need to be able to **run it more than once**, so we move it into a function called `update()`.

In your file, delete everything from `treeLayout(root);` down to (but not including) the closing `</script>`, and put this there instead:

```js
// Give every node an id and a backup copy of its children.
root.descendants().forEach((d, i) => {
  d.id = i;
  d._children = d.children;
});

update();

function update() {
  treeLayout(root);

  let minX = Infinity;
  let maxX = -Infinity;
  root.each(d => {
    if (d.x < minX) minX = d.x;
    if (d.x > maxX) maxX = d.x;
  });
  const height = maxX - minX + margin.top + margin.bottom;

  svg
    .attr("height", height)
    .attr("viewBox", [-margin.left, minX - margin.top, width, height]);

  gLink.selectAll("path")
    .data(root.links(), d => d.target.id)
    .join("path")
    .attr("class", "link")
    .attr("d", linkPath);

  gNode.selectAll("g")
    .data(root.descendants(), d => d.id)
    .join(enter => {
      const g = enter.append("g")
        .attr("class", d => (d._children ? "node node--folder" : "node"))
        .on("click", (event, d) => {
          if (!d._children) return;                   // a file: nothing to toggle
          d.children = d.children ? null : d._children;
          update();
        });

      g.append("circle").attr("r", 5);

      g.append("text")
        .attr("dy", "0.32em")
        .attr("x", d => (d._children ? -10 : 10))
        .attr("text-anchor", d => (d._children ? "end" : "start"))
        .text(d => d.data.name);

      return g;
    })
    .attr("transform", d => `translate(${d.y},${d.x})`)
    .select("circle")
    .attr("fill", d => (d._children && !d.children ? "#3b6fb6" : "#fff"));
}
```

Reload and click `src`. Its children disappear, the tree closes the gap, and the `src` circle turns solid blue. Click it again and they return.

Four things changed from Step 5. Each one matters.

### 7.1 Keys: `.data(array, d => d.id)`

By default, the data join matches data to elements **by position**: first item with first element, second with second. That breaks as soon as nodes disappear from the middle of the array. The circle that used to be `public` would suddenly be told it is `tests`.

The second argument to `.data()` is a **key function**. It tells D3 how to recognize the same node across updates. We gave every node a number in `d.id`, so `d => d.id` means "match by id, not by position". For links we use the id of the child (`d.target.id`), since every child has exactly one link going into it.

### 7.2 `.join()` with an `enter` function

`.join("g")` is the short form. The long form lets you say exactly what to do with **new** elements:

```js
.join(enter => {
  const g = enter.append("g");
  // ...set up things that only happen once...
  return g;
})
```

This matters because `update()` runs many times. The circle, the text, and the click handler should be added **once**, when a node first appears. Otherwise each click would stack another circle and another label into every group.

Whatever comes *after* `.join(...)` runs for new **and** existing elements. That's where the `transform` goes, because positions change on every update.

### 7.3 The click handler

```js
.on("click", (event, d) => {
  if (!d._children) return;
  d.children = d.children ? null : d._children;
  update();
});
```

D3 passes two arguments to every event handler: the browser `event`, and `d`, the datum of the element that was clicked. So we always know *which* node was clicked without looking anything up.

The middle line is the toggle: if `children` is currently set, clear it; otherwise restore it from the backup.

### 7.4 `_children` instead of `children`

In Step 5 the label side was decided by `d.children`. Now `d.children` changes when you click, so a collapsed folder would look like a file. `d._children` never changes, which makes it the reliable "is this a folder?" test.

And the fill rule reads naturally: `d._children && !d.children` means "has children, and they're currently hidden".

Collapsing a parent does not reset what's inside it. If you open `components`, collapse `src`, then open `src` again, `components` is still open. That falls out for free, because we only ever touch the clicked node.
{: .notice--info}

---

## 8. Step 7: Animate It

Right now nodes pop in and out instantly. The finished version slides them. The plan:

- **New nodes** start at the clicked node's position, then slide out to their own place.
- **Removed nodes** slide back into the clicked node, then disappear.
- **Everything else** glides to its new position.

A **transition** in D3 is almost free. Anywhere you write `.attr(...)`, you can put `.transition()` in front and D3 animates from the current value to the new one:

```js
selection.attr("opacity", 1);                // instant
selection.transition().attr("opacity", 1);   // animated
```

We need three additions.

**1. `update` needs to know which node was clicked.** We call that node `source`, so the handler becomes `update(d)` and the first call becomes `update(root)`.

**2. One shared transition**, so everything moves together. It also animates the SVG's height and camera:

```js
const t = svg.transition()
  .duration(350)
  .attr("height", height)
  .attr("viewBox", [-margin.left, minX - margin.top, width, height]);
```

Passing `t` into `.transition(t)` elsewhere means "animate in sync with that one".

**3. Remember the old positions.** When a node is clicked, the layout moves it. New children should grow from where it *was* (so they start under your cursor), and removed children should shrink to where it's *going*. So at the end of every update we save each node's position:

```js
root.each(d => {
  d.x0 = d.x;
  d.y0 = d.y;
});
```

With those, `.join()` gets all three of its functions. Here it is for the nodes:

```js
const node = gNode.selectAll("g")
  .data(root.descendants(), d => d.id)
  .join(
    enter => {
      const g = enter.append("g")
        .attr("class", d => (d._children ? "node node--folder" : "node"))
        .attr("transform", `translate(${source.y0},${source.x0})`)   // start at the clicked node
        .attr("opacity", 0)                                          // and invisible
        .on("click", (event, d) => {
          if (!d._children) return;
          d.children = d.children ? null : d._children;
          update(d);
        });
      // ...circle and text, same as before...
      return g;
    },
    update => update,
    exit => exit.transition(t)
      .attr("transform", `translate(${source.y},${source.x})`)       // slide into the clicked node
      .attr("opacity", 0)
      .remove()                                                      // then delete
  );

node.transition(t)
  .attr("transform", d => `translate(${d.y},${d.x})`)                // everyone glides into place
  .attr("opacity", 1);
```

The three functions are the three things that can happen to an element during a join:

| Function | Elements it gets | What we do |
|---|---|---|
| `enter` | Data with no element yet (just expanded) | Create at the parent's old spot, invisible |
| `update` | Data that already has an element | Nothing special, so we return it as is |
| `exit` | Elements whose data is gone (just collapsed) | Animate into the parent, then `.remove()` |

`.remove()` on a transition waits until the animation ends before deleting the element. That's what makes the exit visible.

The links work the same way. A new link starts as a zero-length curve sitting on the clicked node, and a removed link shrinks back to one. A small helper builds that:

```js
const collapsedLink = (x, y) => linkPath({ source: { x, y }, target: { x, y } });
```

The complete version of all this is in Section 10.

---

## 9. Step 8: Start Collapsed

A big tree is overwhelming when it opens fully expanded. Since "collapsed" just means `children = null`, starting collapsed is one line in the setup loop:

```js
root.descendants().forEach((d, i) => {
  d.id = i;
  d._children = d.children;
  if (d.depth >= 1) d.children = null;   // only the root starts open
});
```

Change the number to control how much is open at the start: `d.depth >= 2` opens two levels, and removing the line opens everything.

The order matters here. `root.descendants()` builds its array **before** the loop runs, so every node still gets visited even though we're collapsing nodes as we go.

---

## 10. The Complete Code

Save this as `tree.html` and open it. This is exactly the file running in the demo at the top of this post.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>D3 Collapsible Tree</title>
  <style>
    body { font-family: system-ui, sans-serif; margin: 16px; background: #fff; color: #222; }
    .link { fill: none; stroke: #b8c0cc; stroke-width: 1.5px; }
    .node circle { stroke: #3b6fb6; stroke-width: 1.5px; }
    .node text { font-size: 13px; paint-order: stroke; stroke: #fff; stroke-width: 3px; }
    .node--folder { cursor: pointer; }
  </style>
</head>
<body>
  <svg id="tree"></svg>

  <script src="https://cdn.jsdelivr.net/npm/d3@7"></script>
  <script>
    const data = {
      name: "my-website",
      children: [
        {
          name: "src",
          children: [
            {
              name: "components",
              children: [
                { name: "Header.js" },
                { name: "Footer.js" },
                { name: "TreeView.js" }
              ]
            },
            {
              name: "pages",
              children: [{ name: "index.js" }, { name: "about.js" }]
            },
            { name: "app.js" }
          ]
        },
        {
          name: "public",
          children: [{ name: "index.html" }, { name: "favicon.ico" }]
        },
        { name: "tests", children: [{ name: "app.test.js" }] },
        { name: "package.json" },
        { name: "README.md" }
      ]
    };

    const width = 760;
    const margin = { top: 20, right: 20, bottom: 20, left: 90 };
    const rowHeight = 28;  // vertical space for each node
    const colWidth = 170;  // horizontal space for each level

    const root = d3.hierarchy(data);
    const treeLayout = d3.tree().nodeSize([rowHeight, colWidth]);
    const linkPath = d3.linkHorizontal().x(d => d.y).y(d => d.x);

    const svg = d3.select("#tree").attr("width", width);
    const gLink = svg.append("g");
    const gNode = svg.append("g");

    // Give every node an id and a backup copy of its children,
    // then start with only the first level open.
    root.descendants().forEach((d, i) => {
      d.id = i;
      d._children = d.children;
      if (d.depth >= 1) d.children = null;
    });

    // x0/y0 = where a node was drawn last time.
    root.x0 = 0;
    root.y0 = 0;

    svg.attr("height", 0).attr("viewBox", [-margin.left, 0, width, 0]);

    update(root);

    // source = the node that was clicked.
    function update(source) {
      treeLayout(root);

      let minX = Infinity;
      let maxX = -Infinity;
      root.each(d => {
        if (d.x < minX) minX = d.x;
        if (d.x > maxX) maxX = d.x;
      });
      const height = maxX - minX + margin.top + margin.bottom;

      const t = svg.transition()
        .duration(350)
        .attr("height", height)
        .attr("viewBox", [-margin.left, minX - margin.top, width, height]);

      // A link with zero length, sitting on one point.
      const collapsedLink = (x, y) => linkPath({ source: { x, y }, target: { x, y } });

      // ----- Links -----
      gLink.selectAll("path")
        .data(root.links(), d => d.target.id)
        .join(
          enter => enter.append("path")
            .attr("class", "link")
            .attr("d", collapsedLink(source.x0, source.y0)),
          update => update,
          exit => exit.transition(t)
            .attr("d", collapsedLink(source.x, source.y))
            .remove()
        )
        .transition(t)
        .attr("d", linkPath);

      // ----- Nodes -----
      const node = gNode.selectAll("g")
        .data(root.descendants(), d => d.id)
        .join(
          enter => {
            const g = enter.append("g")
              .attr("class", d => (d._children ? "node node--folder" : "node"))
              .attr("transform", `translate(${source.y0},${source.x0})`)
              .attr("opacity", 0)
              .on("click", (event, d) => {
                if (!d._children) return;               // a file: nothing to toggle
                d.children = d.children ? null : d._children;
                update(d);
              });

            g.append("circle").attr("r", 5);

            g.append("text")
              .attr("dy", "0.32em")
              .attr("x", d => (d._children ? -10 : 10))
              .attr("text-anchor", d => (d._children ? "end" : "start"))
              .text(d => d.data.name);

            return g;
          },
          update => update,
          exit => exit.transition(t)
            .attr("transform", `translate(${source.y},${source.x})`)
            .attr("opacity", 0)
            .remove()
        );

      // Filled circle = a folder with hidden children.
      node.select("circle")
        .attr("fill", d => (d._children && !d.children ? "#3b6fb6" : "#fff"));

      node.transition(t)
        .attr("transform", d => `translate(${d.y},${d.x})`)
        .attr("opacity", 1);

      // Remember where everything is for the next update.
      root.each(d => {
        d.x0 = d.x;
        d.y0 = d.y;
      });
    }
  </script>
</body>
</html>
```

---

## 11. Mistakes That Bite Beginners

**Following an old tutorial.** Many collapsible-tree tutorials online were written for D3 v3 or v4. If you see `d3.layout.tree()`, `d3.svg.diagonal()`, or a click handler written as `function(d) { ... }`, the code is from that era and will fail in v7. In v7 it's `d3.tree()`, `d3.linkHorizontal()`, and `(event, d) => { ... }`.

**Mixing up `x` and `y`.** For a left-to-right tree it is always `translate(${d.y},${d.x})`, and the link generator needs `.x(d => d.y).y(d => d.x)`. If your tree comes out top-to-bottom, or the lines don't meet the circles, check this first.

**Forgetting the key function.** Without `d => d.id` in `.data()`, collapsing works by accident sometimes and scrambles labels other times. Any join that runs more than once on changing data should have a key.

**Writing `d.name`.** After `d3.hierarchy`, your fields live in `d.data`. `d.name` is `undefined`, and you get a tree of empty labels with no error.

**Appending inside `update()` without `enter`.** Writing `node.append("circle")` after the join adds a new circle to every node on every click. Things that should happen once belong inside the `enter` function.

**Black blobs instead of lines.** That's a missing `fill: none` on the paths.

**A top-level variable named `top`.** This one caught me while writing this post. In a plain `<script>` tag, `let top = ...` fails with `Identifier 'top' has already been declared`, because `window.top` already exists in every browser, and nothing draws at all. That's why the code uses `minX` and `maxX`. If your page is blank, open the console (F12) first.

**Forgetting to call the layout again.** Changing `d.children` doesn't move anything by itself. Positions only change when `treeLayout(root)` runs, which is why it's the first line of `update()`.

---

## 12. Recap and Where to Go Next

The whole tree is five ideas stacked on top of each other:

1. **Selections** find elements and change them: `d3.select(...).append(...).attr(...)`.
2. **The data join** makes one element per data item: `.selectAll().data().join()`.
3. **`d3.hierarchy`** turns nested data into nodes; `descendants()` and `links()` flatten it for the join.
4. **`d3.tree()`** only calculates `x` and `y`. You draw.
5. **Collapsing is a data change**: set `children = null`, run the layout, run the join. The `enter` and `exit` functions decide how nodes arrive and leave.

Ideas to try next, roughly from easy to hard:

- Replace `data` with your own tree: an org chart, a family tree, or your notes.
- Add "Expand all" and "Collapse all" buttons. Each one is a loop that sets `children` on every node, followed by `update(root)`.
- Load the data from a file with `d3.json("tree.json").then(data => { ... })`. This needs a local web server, because browsers block file loading from `file://` pages.
- Add zoom and pan for big trees with `d3.zoom()`.

References:

- [D3 documentation](https://d3js.org/)
- [d3-hierarchy: hierarchy, tree, descendants, links](https://d3js.org/d3-hierarchy)
- [d3-selection: joining data](https://d3js.org/d3-selection/joining)
- [d3-transition](https://d3js.org/d3-transition)
- [Collapsible tree by Mike Bostock (Observable)](https://observablehq.com/@d3/collapsible-tree), the classic example this pattern comes from
