# Forma.3D · User manual

*Parametric 3D modeller for 3D printing · version 2.0.7*

## What's new in version 2.0.7

- Enhancement: **Choice of AI clients at install time**: the installer asks which clients to set up (Claude, GitHub Copilot, Cursor, Codex, Gemini CLI, Mistral Vibe, Grok Build), with several choices possible, and only installs their files.

## 1. The interface

![Forma.3D main window](images/en-GB/interface.jpg)

*The main window with a box selected.*

- **Top bar**: project name (orange dot: unsaved changes), *File* and *Help* menus, **tabs of the open projects**, *New project* button, undo / redo, show or hide the project tree, and light or dark theme.
- **Workspace tabs**, below the top bar: *Model* (3D design), *Mesh* (mesh bodies, see [Mesh mode](#9-mesh-mode)) and, during a sketch, *Sketch*.
- **Toolbar**: SKETCH, SOLIDS, EDIT, REFERENCES, IMPORT and INSPECT groups. In Mesh mode, SOLIDS and EDIT are replaced by the MESHES, PREPARE and EDIT bars of the mesh.
- **View tools** (top left of the view) and the *Pivot* and *View* selectors.
- **Length unit**, top right of the view: the **mm / in** toggle shows and accepts lengths in millimetres or inches (see [Preferences](#16-help-preferences-and-about)).
- **Project tree** and **steps** on the left; drag the panel by its title to move it.
- **Navigation cube** at the top right.
- **Reminder** of the mouse gestures at the bottom of the view. In a sketch, it is replaced by the help for the active tool.
- **Status bar**, at the bottom of the window: number of active steps, length unit and program version.

## 2. Navigating the 3D view

| Gesture | Action |
| --- | --- |
| Middle-click + drag | Pan the view, in 3D as in 2D. |
| `Shift` + middle-click + drag | Rotate the view around the pivot, with no stop (you can go under the part and keep rotating). |
| Wheel | Zoom in / out. |

The **rotation pivot** is the centre of the selected object, otherwise the centre of all the objects, otherwise the centre of the scene. The *Pivot* selector chooses *Global centre* or *Selected object*; the *View* selector chooses the *Isometric* or *Perspective* projection. To its right, the *Display* selector chooses the **display mode**; this selector and the cube button's menu offer the same four modes.

![Navigation cube](images/en-GB/viewcube.jpg)

*The navigation cube.*

### The navigation cube

- Click a **face** (TOP, FRONT, RIGHT…): the corresponding face view.
- Click an **edge**: 45° rotation about that edge.
- Click a **corner** (handle): three-quarter view on that corner.
- The X, Y and Z axes show the orientation of the scene. Their origin 0,0,0 is the back-left-bottom corner of the cube, hidden in the default view: each axis runs along a hidden edge and leaves the cube at the opposite corner.

### View tools

![View tools](images/en-GB/view-tools.jpg)

*Select, select edges, rotate, grid, display mode and origin.*

The **Display mode** button (cube) opens a menu of four modes; the `W` key cycles through them in this order:

- *Shaded* (default): shaded faces, with no lines;
- *Shaded, visible edges*: the same faces, with the visible edges as thin lines;
- *Wireframe, visible edges*: faces are not painted but still hide the edges behind them;
- *Wireframe*: all edges, front and back, inner parts included, with the same continuous line.

The lines are the real edges of bodies (sharp edges, the boundaries between fillets and flat faces, and the outlines of curved surfaces, which follow the rotation of the view) and, for mesh objects, all the mesh edges. The boundary between two curved surfaces that blend without an angle is not drawn. Faces and edges remain selectable in all four modes. The mode is saved with the project.

![Display mode menu](images/en-GB/display-modes.jpg)

*The four modes, from the cube button.*

The **grid** (grid button) has two levels of squares: the small ones (thin lines) are a tenth of the large ones (thick lines); the two stay clearly distinct at every zoom level. As you zoom, the step changes by powers of 10 (0.1 → 1 → 10 → 100…) so the squares keep the same size on screen: when the small squares become too dense, they fade out, the thick lines become the thin lines and the lines ten times further apart become the thick lines. The unit is that of the **mm / in** toggle.

![Adaptive grid](images/en-GB/grid.jpg)

*Adaptive grid: small squares of one unit, large squares of ten.*

The **origin** (axes, central planes, centre point) is hidden by default; it appears automatically when a plane has to be chosen (sketch, construction plane, shape), and the last button shows it on request.

## 3. Selecting

| Gesture | Selection |
| --- | --- |
| Click an object | The face clicked (and its object). |
| Click near a sharp edge | The edge (hover in blue, thicker line; selection in orange, thicker still). A curved edge is selected as a whole, however many segments are used to draw it: circle of a cylinder, rim of a hole, junction of two surfaces of revolution, edge of a fillet. In the history, the edge follows changes made in earlier steps. |
| Click near a corner | The corner (orange dot). |
| `Ctrl` or `Shift` + click | Adds or removes a face, an edge, a corner or a sketch curve: multiple selection mixes all three on the same body. |
| Left-click + drag | Selection box: selects the objects entirely inside the box. |
| Right-click + drag | Lasso: draw a loop; the objects entirely inside it are selected. |
| `Ctrl` + click in the project tree | Adds an object to, or removes it from, the multiple selection. |

![Multiple selection of two faces](images/en-GB/multi-selection.jpg)

*Two faces selected with `Ctrl` + click.*

### Rectangle and lasso selection

In the view bar (and, in a sketch, next to the selection actions), the *Select* command offers three modes: **Click** (default, unchanged), **Rectangle** and **Free** (lasso). Choose a mode by clicking its button; clicking it again, `Esc` outside a drag, or choosing another tool returns to Click mode. The chosen mode stays active after each selection. It exists in all three work modes: sketch, solids and meshes.

| Mode | Gesture | Items selected |
| --- | --- | --- |
| Rectangle | Drag **left to right** | Items **entirely inside** (solid outline). |
| Rectangle | Drag **right to left** | Items **touched**, even partly (dashed outline, different tint). |
| Free | Draw an outline by hand | Items touched by the enclosed region; the outline closes automatically (dashed line) and every loop of a self-crossing path counts. |

- With no key, the area **replaces** the selection; with `Ctrl` or `Shift` it is **added** to it. An empty area clears the selection (or leaves it unchanged with the key).
- A press followed by a very small movement is a simple click. In Rectangle or Free mode a drag always starts an area, even over an object (it is not moved); a drag that starts on a manipulator, arrow or handle acts on it.
- `Esc` while drawing cancels the area: the previous selection and the tool stay. The items that would be selected are highlighted live.
- Only **visible** items are selected. The **See-through** option (Rectangle and Free modes, 3D view) also includes items hidden behind other objects; hidden objects and the part cut away by a section plane are never selected.
- In a sketch the area selects points, segments, arcs, circles and curves; a closed surface is selected only if it is entirely inside, even in "touched" mode. In the 3D view and in Mesh mode the area selects whole objects.

## 4. The toolbar

![Toolbar](images/en-GB/toolbar.jpg)

*The toolbar: greyed-out commands cannot run with the current selection (their tooltip says what to select).*

**Command states.** With nothing selected, every command is available (except *Delete*, which needs an object). A command that acts on the selection, started empty, becomes **active** (coloured icon) and **waits** for a compatible object: a message says which one (“Chamfer: select an edge…”), with no panel and no handles. As soon as a compatible selection appears the command starts and its panel and handles are shown; an incompatible selection is refused with a message giving the expected type, and the command stays waiting. With a prior selection, only the commands that accept this type of object, and this combination of types, stay available; the others are greyed out, with the reason in the tooltip. Toolbars, menus, context menu and shortcuts (`E`, `Shift`+`F`, `M`, `Del`…) follow the same rules. `Esc`, even during numeric entry, leaves the command: preview, handles, panel and active icon disappear and the previous selection comes back.

The **SOLIDS** and **EDIT** menus (under the groups) give access to every command, organised in sections. Each command's tooltip says what it does.

![Solids menu](images/en-GB/menu-create.jpg)

*The Solids menu.*

![Edit menu](images/en-GB/menu-modify.jpg)

*The Edit menu.*

### Customising the toolbar

- **Add** a command: open the menu and drag an item to the bar; a gap opens where it will be inserted.
- **Move** an icon: drag it within its bar.
- **Remove** an icon: drag it out of the bar.
- The number of icons is limited only by the window width; if the window gets narrower, the last icons are hidden and reappear later.
- The same gestures (add from a menu, move, drag out of the bar to remove) work in **Mesh mode** (layout remembered) and in the **sketch editor**.

![Dragging a command into the bar](images/en-GB/toolbar-drag.jpg)

*Dragging “Sphere” from the menu: the insertion gap opens.*

## 5. Creating shapes

Shapes are drawn in three steps at most. `Esc` or *Cancel* abandons at any time.

### The box

1. **Choose the base plane**: click a central plane, a construction plane or a planar face. If a face or a plane is already selected, this step is skipped. The origin appears so that you can choose the plane.
2. **Draw the rectangle**: click the first corner, then the opposite corner. The dimensions are shown in the middle of the sides; type a value to fix it, `Tab` moves to the other dimension, `Enter` confirms. The rectangle follows the mouse; the dimensions can be edited.
3. **Set the height**: drag the arrow or type the value in the floating input, then `Enter` or ✓. A negative value builds the box on the other side of the plane. The height arrow and its input.

On a plane parallel to the axes, the box stays parametric: its X, Y and Z dimensions can be edited in the steps. Y grows it from its base, which stays on its plane; the operations placed on a moved face (extrusion, hole) follow it.

### Cylinder, sphere, torus, pipe, coil

Same principle: choose the plane, click the **centre**, then set the **radius** (click or type).

![Cylinder radius](images/en-GB/cylinder-radius.jpg)

*The radius follows the mouse; the floating input lets you type the value.*

| Shape | After the radius |
| --- | --- |
| Sphere | Created at once, sitting on the plane. |
| Torus | Second drag: tube radius; created lying on the plane. |
| Cylinder | Height arrow (2 × radius by default). |
| Pipe | Second drag: wall thickness, then height arrow. |
| Coil | Height arrow (4 × radius by default). |

Shapes are placed on the positive side of the chosen plane and follow its normal, whatever the plane.

## 6. Sketches

Click **Sketch**, then the plane (central plane, construction plane or face). When you hover over a central plane or a flat face, the **grid appears in that plane** (curved faces show none); a click opens the sketch on that plane. The 3D view then turns to **face the sketch plane** and stays aligned under the drawing: wheel zoom and panning act on both at once. Displayed objects remain visible, in front of and behind the plane, except the previous outline of the sketch being edited; clicks always act on the sketch.

![Grid when hovering over a face](images/en-GB/sketch-grid-preview.jpg)

*Choosing the plane: the grid appears on the hovered face.*

When a command uses the sketch (Extrude, Revolve, Drill, Sweep…), the sketch is **hidden** once the command is confirmed. It stays in the project tree: the eye shows it again. If the command is cancelled or fails, the sketch stays visible; undoing the step (`Ctrl`+`Z`) shows it again.

### Sketching on an object face

Select a planar face, then click **Sketch** (or click the face while choosing the plane):

- the object that carries the face stays displayed under the drawing, highlighted, with the rest of the scene;
- the outlines of the face (outer outline and holes) **and of every other face lying in the same plane**, on the same object or on other objects, are taken over as ordinary sketch **segments, arcs and circles**;
- these outlines stay **linked to the objects**: when a project parameter changes (the wall thickness of a hollow, for example), they are read again from the recomputed bodies, the sketch is solved again and the extrusions that depend on it follow. Projected elements (ordinary shapes, ids `proj-n`) are only refreshed when a parameter changes; a deleted projected element comes back then;
- these items are not linked to the objects: you can edit, constrain or **delete** them (`Del`). A deleted item does not come back: the corresponding object no longer affects the sketch;
- each outline taken over forms **a single 2D shape**: its segments stay joined, horizontal or vertical sides stay so, and right angles stay square. A **driving dimension** on one of its sides therefore changes the whole shape, which **detaches from the original 3D object** (the object, visible below, is not modified). Outlines of different faces remain independent.

![Sketch editor](images/en-GB/sketch.jpg)

*The sketch editor with a rectangle.*

- **DRAW**: line, centre line, rectangle, circle, arc, polygon, ellipse, spline, point, text, dimension.
- **3-point arc** (*Draw › Arc › 3-point arc*): click the **start**, then the **end**: a segment is drawn. Then **drag** a point of the segment (press, move, release): the segment bends into an arc passing through the dragged point, on either side of the segment. Without dragging, a click on the segment then a click elsewhere confirms the arc the same way. `Esc` cancels without creating anything; if the point stays on the segment, no arc is created and a message says so.
- **EDIT**: select, move / rotate, fillet a corner, chamfer a corner.
- **CONSTRAINTS**: horizontal / vertical, coincident, tangent, equal length, parallel, perpendicular, lock, midpoint, concentric, symmetry, construction geometry.
- Colours: unselected items are orange; the item clicked turns blue (for a rectangle or a polyline, only the side clicked).
- Selection: click, `Ctrl`/`Shift` + click to add, double-click to select a whole outline; clicking an **intersection point** (small orange circle) selects it, and the *Point* button of the options bar creates a single point there (with no intersection point selected, this button opens the Point tool); `Ctrl` + click near a **corner** selects the corner (orange circle): the Fillet a corner and Chamfer a corner tools then process all the selected corners.
- **Grid**: two families of lines, the **units** (main lines) and their **tenths** (secondary lines), as in the 3D view. Zooming in, the secondary lines become the units and new tenths appear; zooming out, the tenths fade away, the units become the tenths and new units, ten times further apart, appear (steps in powers of 10 of the displayed unit, with a continuous fade). The corner of the drawing shows the step of the secondary lines and of the main lines.
- *Snap*: the box snaps the cursor to the grid. **Geometry snapping** works whether or not the box is ticked, and takes precedence over the grid: within 8 screen pixels, at any zoom, the cursor is placed exactly on the point, which stays snapped up to 11 pixels. The targets are **corners and end points** (orange square: vertices of a rectangle, polyline or polygon, junctions of a slot, ends of a line, arc or curve), **intersections** (X cross), the **centres** of circles, arcs, ellipses and elliptical arcs (green circled cross, labelled “Centre”, even in empty space), the **midpoints** of sides and arcs (triangle) and, when none of these is in range, any point on a shape. The nearest to the cursor wins; at equal distance: corner, intersection, centre, then midpoint. For an intersection or a centre, the shapes concerned are highlighted with a halo. Construction shapes count too. Drawing tools use all these points, as do *Stretch* (when dragging a vertex) and the centre point of the circular pattern. The **centre of a polygon** drawn with the Polygon command is a snap point too, as long as the polygon stays regular (moved, rotated, mirrored or uniformly scaled); it disappears once you deform the outline. Polygons from older projects and regular outlines drawn by hand have none. `Ctrl`+`C` / `Ctrl`+`V` to copy and paste.
- **OK** saves the sketch in the project; **Cancel** abandons it.

### Entering dimensions in the drawing

While you draw, a **floating input** offers the values of the **next point**. They follow the mouse as long as you type nothing: drawing with the mouse alone works as before.

- **Typing**: type a digit straight from the drawing (or press `Tab`), without clicking the field. A typed value is **locked** and the preview updates; the other fields keep following the mouse. Clearing a field releases it.
- `Tab` and `Shift`+`Tab` move between fields. `Enter` (or ✓) places the point; a click in the drawing places it too, keeping the locked values. `Esc` (or ✕) cancels the shape in progress.
- Both the comma and the point are accepted; lengths use the document unit (mm or in), angles are in degrees, positive anticlockwise.
- **First point** (and single points): **X** and **Y** coordinates. **Following points** of lines, polylines and curves: **length** and **angle** from the previous point. In a polyline or a curve, `Enter` with nothing typed finishes the shape.

| Shape | Values offered after the first point |
| --- | --- |
| Line, construction line, centre line | Length, angle (centre line: total length) |
| Ray, reference line, axis | Angle |
| 2-point and centre rectangle, ellipse | Width, height |
| 3-point rectangle | Length and angle of the first side, then height |
| Circle | Radius (centre) or diameter and angle (2 points); 3 points: chord, then radius |
| 3-point arc | Chord length and angle, then radius |
| Centre arc, concentric arc | Radius and start angle, then arc angle (up to 360°, negative clockwise) and radius |
| Elliptical arc | Major radius and orientation, minor radius, start angle, arc angle (180° at most) |
| Polygon | Radius, angle, number of sides (3 to 64) |
| Straight slot, curved slot | Length and angle between points, then width |

**Where the input sits**: it is anchored to the last point placed, on the side away from the mouse, and avoids shapes, previews, dimensions, markers and handles. It moves only if the drawing comes under it, and stays put when the mouse approaches; its labels and margins let clicks through to the drawing. In a crowded drawing it moves to the edge. For a circle growing towards the input, prefer typing directly or `Tab`.

- **Move / Rotate**: ΔX, ΔY and the angle are offered as soon as the command starts, with a **preview**; `Enter` applies, and a second time (with no change) finishes. Clicking an arrow, the square or the round handle keeps only its fields. After `Ctrl`+`V`, the same input places the copy.
- **Stretch**: drag as usual, or **click** a vertex or a side without dragging, type ΔX and ΔY, then press `Enter`.
- In the pattern panels and the *Constraint by type…*, *Parametric pattern…* and *Equation curve* forms, `Enter` confirms like the button.

![Floating input of a rectangle](images/en-GB/sketch-input.jpg)

*Rectangle in progress: the width is typed, the height follows the mouse.*

### Dimensioning a sketch

Choose *Dimension* (ruler), click the item to dimension (a click *near* the segment, arc or circle is enough; near a **corner** between two sides, circled in blue on hover, you get an **angular dimension**), move the mouse to place the dimension, then click. A dimension applies to **a single item**: if it is already selected before you start the command, you just place the dimension; with several items selected, the command asks you to click just one. Once the dimension is placed, the Select tool takes over (the new dimension is selected). Drag a placed dimension to move it. The **dimension type**, in the options bar, is *Automatic* by default:

| Item clicked | Automatic dimension | Other possible types |
| --- | --- | --- |
| Segment, side of a rectangle or polyline | Length (e.g. `50`) | Angle to the horizontal (e.g. `26.6°`) |
| Circle | Diameter (e.g. `Ø30`) | Radius |
| Arc or rounded corner of an outline | Radius (e.g. `R15`) | Diameter, arc length (e.g. `⌒47.12`), chord (Length) |

Dimensions follow the technical drawing standard (ISO 129-1): extension lines slightly detached from the object and extending past the dimension line, filled arrowheads (moved outside when space is short), value above the dimension line and readable from the bottom or the right, without a unit (dimensions are in the unit chosen with the **mm / in** toggle). For a diameter or a radius, place the dimension outside the circle to put the value on the extension of the dimension line.

![Sketch dimensions](images/en-GB/sketch-dimensions.jpg)

*Lengths, angle, diameter Ø, radii R (including that of a fillet) and arc length ⌒.*

### Constraints: colour, badges and locking

A segment, arc, circle or vertex held by a **constraint** or a **dimension** is shown in **purple**. It can no longer be moved, stretched, rotated, shortened, filleted or chamfered directly: a notice reminds you how to free it. Only the part that is held is locked: on a rectangle where only the bottom side is dimensioned, that side is purple and the others stay free as long as they do not move it.

**Freedom indicator**: at the top centre of the drawing area, a badge always shows whether the sketch is *fully constrained*, or how many degrees of freedom it still has (“1 degree of freedom”: a dimension is still missing). If two dimensions contradict each other, it turns red and names the conflicting constraints (“Over-constrained”).

![Degrees of freedom indicator](images/en-GB/sketch-freedom.jpg)

*The freedom indicator at the top of the drawing area: here 11 degrees of freedom are still free.*

- **Edit a dimension**: double-click the dimension, type the value, then `Enter`. The dimension becomes *driving* (purple) and the geometry is recalculated. Lengths, angles and circle diameters / radii can be driven; the radius or length of an outline arc remain reference dimensions.
- **Selection expected by each constraint**: *Horizontal / vertical*, *Lock*: 1 item; *Coincident* (nearest ends), *Tangent* (line/circle or two circles), *Equal length*, *Equal distances*, *Parallel*, *Perpendicular*, *Concentric*, *Equal radius*: 2 items; *Midpoint*: a point and a line; *Symmetry*: two items (nearest X or Y axis) or two items, then the axis line.
- **Apply a constraint**: select the items (for two sides of the same rectangle: click the first, `Ctrl`+click the second), then click the constraint icon in the *Constraints* bar: it is applied at once and a blue banner under the bar shows the result (click it to close it). The *Horizontal / vertical* icon makes a mostly lying item horizontal and a mostly upright item vertical. The *Constraints* menu (under the bar) remains available for every variant (Equal radius, Equal distances…).
- **Constraint badges**: each geometric constraint shows a small badge of its own type next to the constrained object:

| Badge | Constraint | Badge | Constraint |
| --- | --- | --- | --- |
| — | Horizontal | \| | Vertical |
| ∥ | Parallel | ⊥ | Perpendicular |
| = | Equal length | ◎ | Concentric |
| ⊃ on a line | Tangent | ○○ | Coincident |
| ◇ on a line | Midpoint | padlock | Locked point |
| ▷\|◁ | Symmetry | ∠ | Angle |

- **Delete a constraint**: click its badge (it turns dark purple and the constrained object lightens), then `Del` or the small red ✕. For a dimension: click it, then `Del`. The freed object returns to its original colour and can be edited again.
- Hovering over a badge shows the name of the constraint.

![Sketch constraints](images/en-GB/sketch-constraints.jpg)

*Horizontal line (badge —), dimensioned rectangle side and circle: constrained items in purple; selected badge with its ✕ for deletion.*

### Filleting and chamfering a sketch corner

Choose *Fillet a corner* or *Chamfer a corner*: a circle marks each possible corner. Click the corners to process (a second click removes a corner), or click two sides that meet. From the first corner, a **floating input** appears next to the corner and the preview updates:

- **Fillet a corner**: type the radius **R**, then `Enter` (or ✓). `Esc` (or ✕) cancels.
- **Chamfer a corner**: choose *Equal distance*, *Two distances* (D1 on the first side, D2 on the second) or *Distance and angle*, type the values, then `Enter`.
- The number shown (×2, ×3…) is the number of corners processed together; an impossible value (sides too short) is reported in red under the input.
- Corners already selected (`Ctrl` + click with the Select tool) are taken over when the tool opens.

![Sketch fillet](images/en-GB/sketch-fillet.jpg)

*Fillet a corner: corner chosen, radius typed in the floating input, dotted preview.*

![Sketch chamfer](images/en-GB/sketch-chamfer.jpg)

*Chamfer a corner: two distances.*

### Offsetting a shape

*Offset* (*Edit* menu) creates a parallel copy of a line, arc, curve, circle, rectangle or outline. The original shape and its dimensions are not changed.

- **Shape**: select it before the command (several shapes are possible), or start *Offset* and then click it. A face outline taken into the sketch is offset as a single piece, corners joined, when all its segments are selected; a single segment is offset on its own.
- **With the pointer**: move the mouse to the wanted side. The dashed preview and the distance in the **floating input** follow the pointer; the input stays near the shape without covering it; the distance is negative inside a closed shape. A click creates the offset.
- **With the keyboard**: type the distance (decimals accepted, in the displayed unit). From the first keystroke the side is kept; the preview updates. Without a sign, the pointer side is kept. For a closed shape, **-** offsets inwards and **+** outwards; for an open shape, **-** switches to the opposite side.
- `Enter`, ✓ or a click in the drawing confirm; `Esc` or ✕ cancel. The copy is selected and the *Select* tool comes back.
- **Driven distance**: type `=Name` (or `=Name/2 + 1`) instead of a number to drive the distance with a project parameter. The copy then stays **linked to its source shape**: when the parameter or the source changes (dimension, projection…), it is recomputed on the same side, and the extrusions that depend on it follow. A linked copy is recomputed on its own: do not add a dimension to it.
- With a numeric distance, the copy is **independent**: changing a dimension of the original shape afterwards does not move it. It has its own sides, which the other sketch commands use like any shape. When one outline surrounds another, a click inside the smaller one picks it; a click between them picks the surface that separates them.

![Sketch offset](images/en-GB/sketch-offset.jpg)

*5 mm outward offset: dashed preview and distance typed near the shape.*

![Offset driven by a parameter](images/en-GB/sketch-offset-parameter.jpg)

*Distance typed as `=Paroi`: the copy stays linked to its parameter.*

### Sketch regions and extrusion

The closed outlines of a sketch bound **regions**. Two nested outlines give two of them: the inside of the smaller one, and the band that separates it from the larger one, with a hole in it.

- **Choosing**: a click in a region selects it alone; `Ctrl` (or `Shift`) + click adds or removes one. The gesture is the same in the sketch and in the 3D view. The regions chosen when you press *OK* are offered to *Extrude*.
- **Extruding**: all the chosen regions are extruded in a single step; the panel shows how many. With *New body*, each region gives its own body; the panel shows *Bodies created: n* and, when regions share an outline (a frame and its inner region), offers *Merge adjoining regions* (ticked by default) to make a single body. The holes of a region stay empty. The *Sketch regions* group lists every region of the sketch (number, area, width): tick one without clicking it, which makes it possible to choose a region too narrow to click. *Slivers* (mean width under 0.3 mm, often left over by almost coincident outlines) are flagged in the list and by a warning when one is selected.
- **Changing the sketch afterwards**: extrusions are recalculated from their region, identified by the elements of its outlines. If the region no longer exists (deleted element, outlines that now cross), a message names the step: its extrusion keeps its last shape. If the recalculation would stop a later step from being computed, the sketch is changed but the extrusions keep their shape, and the reason is shown.

![Extruding two regions](images/en-GB/sketch-regions.jpg)

*A rectangle and its offset: the two selected regions are extruded together.*

![Sketch region list](images/en-GB/extrude-regions.jpg)

*The Extrude panel lists the sketch regions (area, mean width): tick them without clicking in the drawing.*

![Bodies created and merging of contiguous regions](images/en-GB/extrude-merge.jpg)

*Bottom of the panel: number of bodies created and merging of contiguous regions.*

### Inserting text

The *Text* command (*Draw* menu) shows its settings in a **panel on the right edge of the drawing area**, without covering the toolbars. Default setting: **Arial 12 pt Normal**.

- **In the drawing**: click where the text goes, then type. The text appears at once, with a **blinking cursor**; `←`, `→`, `Home`, `End`, `Backspace` and `Delete` correct the entry, `Enter` confirms and `Esc` cancels. Clicking again moves the text.
- **In the panel**: the *Text to insert* field shows the same text; typing in the field updates the drawing in real time.
- **On confirmation**, the text is turned into **closed 2D shapes**: each letter becomes one or more surfaces (holes included: o, a, e…) that volume commands use like any profile. The system font is read only that once (the browser may ask permission to access fonts); if it cannot be read, the letters are drawn with Atkinson Hyperlegible and the sketch says so. **Double-clicking a letter** reopens the command with the text and its settings: confirming replaces the letters.
- **Font**: the list offers the fonts installed on the computer, each name written in its own font; the search box filters the list.
- **Height (pt)** and **style**: a list of heights in points; *Normal*, **B** (bold), *I* (italic), <ins>U</ins> (underline) and ~~S~~ (strikethrough) buttons. *Layout* sets spacing, angle and alignments.

![Sketch Text command](images/en-GB/sketch-text.jpg)

*Text command: the text and its cursor in the drawing, the settings panel on the right.*

### Sketch settings: where to find them

The “Other settings” button is gone: its settings now sit where they belong.

- The **parameters of the sketch being edited** (name, expression, unit) are in *Project › Project parameters*, in the “Parameters of the sketch being edited” section. They apply immediately.
- The **minimum grid step**, which does not depend on the project, is set in *File › Preferences*.
- The *Constraint by type…* and *Parametric pattern…* forms open from the *Constraints* and *Draw* menus.
- A polygon's number of sides is typed in the floating input of the shape; the range of an equation curve is shown under the toolbar with the command.

### Handles and floating input in sketch commands

Like the 3D commands, sketch commands with values show **arrows** (sizes, distances, steps, quantities) and **angle handles** to drag in the drawing: fillet radius; chamfer distances and angle; angle and quantity of *Repeat in a circle*; distances of *Repeat in a grid* (a negative distance places the copies in the opposite direction; the number of copies of each direction is entered with its distance, in the floating input); height, spacing and angle of a text. Clicking or dragging a handle opens a **floating input** next to it: `Enter` confirms the command, `Esc` cancels it. Handles keep the same size on screen at every zoom level, and the command panel stays in sync with them.

**Repeat in a circle**: the panel's *Centre point* button, then a click in the sketch, places the pattern centre (snapping to points, end points, midpoints, shape centres, intersections and the origin). With no choice, the centre is the origin (0, 0). Double-clicking a copy of an existing pattern reopens it for editing.

Copies created by *Mirror copy*, *Repeat in a circle* and *Repeat in a grid* use the **active drawing mode** (construction or normal).

## 7. Solids menu commands

### Embossing text or a drawing

The *Emboss* command (*Volumes* menu) imprints the surfaces of a visible sketch (letters of a text, closed profiles) **raised** (material added) or **engraved** (material removed). It is available as soon as a closed body and a visible sketch with closed surfaces exist.

- **Sketch or text to emboss**: select a letter or a surface before or during the command (a text is taken as a whole; `Ctrl` + click adds surfaces). With no surface chosen, everything drawn is embossed.
- **Projection face**: click the flat face of the body that receives the drawing. It is projected onto it along the sketch direction, like a shadow; a sketch perpendicular to the face is refused. With no face, the drawing is imprinted in the plane of the sketch placed on the body.
- **Type** and **height or depth**: measured from the face, along its normal (handle in the view or floating input).
- **Mirrored text**: flips the drawing left to right (useful for a face seen from the other side).

![Embossing text on a body face](images/en-GB/emboss-text.jpg)

*Emboss: the text “F3D” is projected raised onto the top face of the box; the panel asks for the sketch, the face, the type and the height.*

### Setting parameters: handles and floating input

Commands with parameters (scale, repeat, mirror copy, revolve, loft, drill, thicken, rib, emboss, hollow, tilt face, faces…) do not open a window: each value is set **directly in the 3D view**.

- **Arrow** for a distance, a translation, a thickness, a scale factor or a number of copies; **arc** for a rotation angle. Drag the handle: the value changes and is shown next to it.
- **Clicking a handle** selects it (orange) and shows the **floating input** next to it, on the object, to type the value you want (with ✓ to confirm and × to cancel). Clicking another handle does not create a second input: the same input switches to that value, and the previous one is remembered.
- **Complex parameters** (axis, plane, side, type, base point…) are not in the floating input: they are grouped in the **options panel**, at the bottom right of the view. A command with choices only (Combine bodies, Align, Cut in two…) shows just this panel, with *OK* and *Cancel*.
- When the panel has several kinds of fields, it groups them in sections, always in this order: **Settings** (lists of choices), **Measurements** (values without a handle) and **Result** (new body, add to body, remove from body). A **help line** under a field gives its instructions (for example “Negative value: reverse direction.”).
- **Preview**: every Volumes and Edit command shows its result while you set it, as soon as it opens, and recalculates it at each change (arrow, arc, typed value, choice). The result is exactly what *OK* will give; nothing is added to the steps or to the project tree before you confirm, and clicks still act on the original bodies. A modified body is replaced on screen by its preview; a new body, or added material, appears in a lighter tint; removed material (cut, hole) appears transparent.
- **Impossible value or value being typed** (“-”, “12.”): the field is outlined in red, the preview keeps the last valid result and *OK* is blocked until the value can be calculated. An arrow or arc dragged too far stops at the last possible value.
- **Arcs**: every angle has its dot on an arc drawn in the plane of the rotation, with a tick marking angle zero; the dot follows the mouse without jumping, even beyond half a turn. New settings from the view: draft angle, wall thickness and second distance of *Extrude*; tip angle, countersink angle and counterbore depth of *Drill*.
- `Enter` or *OK* applies the command; `Esc`, *Cancel* or × abandons it. You can still turn the view while setting values.

![Scale handles and floating input](images/en-GB/parameter-handles.jpg)

*Scale: one arrow per X, Y, Z factor; the floating input sits next to the active (orange) arrow, the base point is in the options panel.*

| Command | Purpose and requirements |
| --- | --- |
| New sketch | Opens the sketch editor on a plane. |
| From a profile or a face |  |
| Extrude | Extrudes the closed profile of a sketch or a flat face of a body. The arrow, which starts at the **centre of the surface** to extrude (its centroid; on a curved surface, the middle of the surface), and the input next to it set the distance; the **Extrusion panel**, at the edge of the view, gives in this order:**Push / pull** (tick box, `E`): the face moves and the body it belongs to grows (positive distance) or shrinks (negative distance); Type, Direction and Operation do not apply. On a surface the extrusion cannot handle (side of a cylinder, curved surface), the box is **ticked automatically** and the arrow sets the radius or the offset;**Type**: *Extrusion* (solid profile) or *Thin extrusion* (only a wall of the given thickness follows the outline, inside, outside or centred);**Surfaces**: number of profiles and faces extruded. During the command, clicking a sketch profile or a flat face adds it, a second click removes it. Sketch profiles selected with `Ctrl`/`Shift` + click before starting the command are all included;**Direction**: *One direction*, *Two directions* (second distance on the other side of the plane) or *Symmetric* (the distance is extruded on each side);**Extent**: *Distance*, or *To object*: click a parallel target surface or plane, the distance is calculated up to it (a non-parallel surface is refused);**Taper angle** (°): positive, the profile narrows away from the plane; negative, it widens;**Operation**: *New body*, *Join* or *Cut*. The program suggests it: the extrusion touches no body → new body; it rests on a body outwards → join; it goes into a body → cut. A manual choice is no longer recalculated.The preview updates with every setting. The *Push / Pull* command of the Edit menu is merged into Extrude.Extruding a face: arrow, distance input and Extrusion panel. |
| Revolve | Rotates the closed profile of a sketch around the chosen **rotation axis**: X or Y axis of the sketch, or a line (or construction axis) of the sketch; the profile must stay on one side of the axis. Arc for the angle (negative: other direction). If the sketch sits on a body, the **result** is a new body, or the material is added to or removed from the body. |
| Sweep | Makes a closed profile follow an open path of the same sketch. Sketch on a body: new body, add to body or remove from body. |
| Loft | Joins several sketches with a closed profile (multiple selection), or one sketch to a scaled section. |
| Thicken | Gives thickness to a face or to a closed sketch surface. |
| Ready-made shapes |  |
| Box, Cylinder, Sphere, Torus, Coil | Shapes drawn on a plane (see § 5). |
| Pipe | With no sketch selected: pipe drawn on a plane (see § 5). With a sketch containing **an open path** selected: pipe following the path, **circular, square or triangular** section, size (diameter or side), **hollow** (wall thickness) or solid. |
| Details |  |
| Drill | Select a flat face of a body (or a sketch with points or a circle: one hole on each point or circle), then *Drill*. While you adjust it, the drilled body is **slightly transparent**: the hole shows through it. In the view:the two **green arrows** move the hole on the face; clicking another flat face places it there. The **centre of the face** (centre of the circle for a circular or annular face, centre of gravity of any other flat face) is marked by a circled cross: the hole **snaps** to it within 14 screen pixels, on click as well as when dragging the arrows, and the cross turns solid green; moving away releases it. This marker is display only;the **blue arrows** set the depth, the diameter (with *Clearance*, *Tapped* or *Taper*, it picks the nearest screw size) and, for a counterbored or countersunk hole, the **head diameter**; the dot sets the tip (or countersink) angle.clicking an arrow or the dot opens the **floating input** of its value next to it (as for the cylinder): the typed value, never rounded or snapped, immediately updates the panel, the arrow and the preview; for a green arrow, it is the distance the hole is moved from its position when you clicked. `Enter` or the tick applies it, `Esc` or the cross restores the previous value without closing the command; an invalid value is refused with the same message as in the panel.The **Hole panel** gives: **Face** (the drilled face), then the **Shape settings**: *Extent* (distance or *Through all*; the button next to it flips the direction), *Hole type* (simple, counterbore, countersink), *Tap type* (simple; *Clearance*: clearance hole for an M3 to M36 screw, close, normal or loose fit according to ISO 273; *Tapped*: cascading lists, each choice updating the next ones: **Thread type** (ISO metric profile by default, ANSI unified UNC / UNF / UNEF, ISO metric trapezoidal, ACME, ISO, BSP and DIN parallel G pipe threads), **Size** (nominal diameter, “30.0 mm”, or inch designation “1/4”), **Designation** (pitch variants of that size, coarse pitch or usual series first and by default), internal thread tolerance **Class** (6H by default for ISO metric, 2B for unified, 7H for trapezoidal, 2G for ACME; greyed out for G threads, which have no class), **Direction** (right-hand by default, or left-hand); a field keeps its value when it still exists for the new choice. The **Remember size** box offers the same choice the next time Hole is used, even after a restart (a user preference, not project data); cleared, the command goes back to the defaults. The tap drill hole is drilled at the thread table's diameter and modelled threads follow the profile (60°, 55°, 30° or 29°), pitch and major diameter; the class is saved but the geometry stays at nominal dimensions. A project saved with the former “Standard / Size” list opens unchanged; a thread with no exact equivalent among the new types is reported on opening and kept as it is; *Taper*: tapered 1:16 thread; with Tapped or Taper, the **Modelled threads** box cuts the threads into the bore, unticked it keeps a lighter symbolic representation: drawn helix, smooth geometry), *Drill point* (flat or angled, adjustable angle) and the dimensions next to the diagram (depth, diameter, head diameter and depth); finally the **Objects to cut**: the bodies crossed by the axis are ticked automatically; others can be ticked or unticked. *OK* confirms, *Cancel* (or `Esc`) abandons. A non-circular sketch profile gives a simple flat-bottomed hole.Drill: move arrows (green), depth and diameter arrows (blue), Hole panel. |
| Rib / Multi-rib | Creates a wall along an open curve (a single one for a rib, several for multi-rib). |
| Emboss | Imprints a visible sketch drawing or **text**, raised or engraved, **projected onto the flat face you choose** on a body (see [Embossing text or a drawing](#embossing-text-or-a-drawing)). |
| Copies |  |
| Repeat | Repeat in a grid (rows), in a circle, or along a sketch path. **Distribution**: *Spacing* (the pitch separates two instances) or *Extent* (the pitch, or the angle, is the total distance; 360° spreads over a full turn). **Instances to remove**: type their numbers (“3, 5-6”; 1 is the original). **Operations mode**: instead of a body, reproduces history steps (see What's new). |
| Mirror copy | Mirror image of a body about a global plane (position adjustable with an arrow), the **selected planar face** of the body, or a **construction plane**. **Operations mode**: reproduces history steps on the other side of the plane. |
| Between projects |  |
| Transfer bodies | With bodies selected: sends them to a **new project** (.forma.json file, frozen geometry), or imports here the bodies of another project. With no selection: imports the bodies of another Forma.3D project. |

## 8. Edit menu commands

| Command | Purpose and requirements |
| --- | --- |
| Faces |  |
| Offset face | Slides a planar face along its normal, in either direction; the neighbouring faces stretch (this is not an extrusion). When the selected surface is made of **several non-coplanar facets** (curved surface of a body converted from a mesh), **the whole selected surface** is offset along its normals, not just the clicked facet. |
| Deform face | *Move the face* (X, Y, Z; the neighbouring faces follow) or *Bulge the face*: the face becomes a grid of faces (fineness 1 to 6) raised into a smooth free form, with the height at the centre set by an arrow (negative: hollow). |
| Align face to plane | Brings a planar face onto a global plane or a construction plane. |
| Tilt face | Tilts a planar face by a given angle (draft). |
| Edges |  |
| Chamfer `Shift`+`C` | Chamfers the selected edges or those of a corner (select at least one edge or corner first: a face alone leaves the command grayed out; once the panel is open, clicking a face adds the edges around it); tick **Fillet** in the panel for a rounded edge. The *Fillet* command is merged into Chamfer. |
| Bodies |  |
| Hollow | Hollows a closed body, keeping a wall of the given thickness, with or without opening the selected face. Wall **direction**: inside (outer dimensions kept), outside (the body becomes the cavity) or both sides. |
| Scale | Scales a body (X, Y, Z factors, about its centre or the origin). |
| Combine bodies | Unites two closed bodies, subtracts the tool body from the target body or keeps their common part. The **tool body** is picked with the panel's *Select* button and then a click on the body, in the view or in the browser; the button then shows its name and the cross deselects it. *Unite* on two bodies that touch or overlap merges them into one, which keeps the target body's name: the tool body does not remain. |
| Cuts |  |
| Cut in two | Splits a body into two bodies, with a plane. |
| Split faces / Split by silhouette | Draws a boundary on the faces, along a plane or along the outline seen from a direction, without separating the body. *Split faces* is set with two buttons: the face to divide and the cutting plane. |
| Cut an object | Cuts a sketch (2D object) along a construction plane, a flat face or a sketch surface, extended to infinity. |
| Placement |  |
| Move / Copy | Translation and rotation with handles or values. |
| Align | **Face to face**: `Ctrl`+click a face of the object to move, then the target face of another object; the object comes to rest on it (faces in contact or, with *Flip*, in the same direction), with a gap and an angle about the normal adjustable with handles. With several objects selected (no faces): aligns their minimums, centres or maximums to a reference object. |
| Deletion |  |
| Delete `Del` | Deletes the selected object. |

### Offset face

![Offsetting a face](images/en-GB/stretch.jpg)

*Offset face: the arrow on the face, the distance input at its tip and, at the bottom right, the options panel (Up to a surface); the face slides, the neighbouring faces stretch.*

### Bulging a face

![Bulged face](images/en-GB/face-bulge.jpg)

*Deform face › Bulge the face: the front face has become a smooth surface, raised at the centre.*

### Fillet and chamfer

Select edges, faces and/or corners, then *Chamfer*. The **Fillet** box of the panel chooses the result: ticked, a fillet of a given *radius*; unticked, a chamfer (*equal distance*, *angle and distance* or *two distances*). The panel and the **handles in the view**, placed on the first edge, follow the box: radius arrow for the fillet; distance arrow along one face, second arrow along the other face (two distances) or angle arc for the chamfer. `Shift`+`F` opens Chamfer with the Fillet box ticked, `Shift`+`C` in Chamfer mode. While choosing, clicking an edge, a face or a corner adds its edges (a second click removes them). Convex edge: material is removed; concave edge: material is added; three filleted edges that meet form a spherical corner. The result is shown as a **preview** from the first edge, with the default value, and follows the arrow or the typed value; the arrow stops at the largest possible value, and a typed value that is too large is reported in the panel (the preview then keeps the last valid result). The chosen edges stay drawn at their original place and are still clicked on the original body. *Validate* records exactly what the preview shows; *Cancel* or `Esc` removes it.

![Fillet panel](images/en-GB/fillet-panel.jpg)

*Chamfer with the Fillet box ticked: number of edges, radius and fillet preview.*

![Fillet result](images/en-GB/fillet-result.jpg)

*The result, with spherical corners.*

## 9. Mesh mode

A **mesh body** is made of triangles, like an STL file: it has no exact shape history. Imported STL, OBJ and 3MF files are mesh bodies, as are the bodies produced by the commands below. They keep their **golden tint** in every mode; Model bodies keep their usual colour, even in Mesh or Sketch mode.

![Model, Mesh and Sketch tabs](images/en-GB/workspace-tabs.jpg)

*The workspace tabs: here the sketch is on hold while the Model tab is displayed.*

- Click the **Mesh** tab: the MESHES, PREPARE and EDIT bars of the mesh replace SOLIDS and EDIT. Each bar shows all its commands; its title opens the menu (thumbnails and labels).
- A command opens a **panel** on the right: body concerned, mesh state (number of faces, closed or open, groups), settings, then *OK*. Each command is a step: `Ctrl`+`Z` undoes it.
- **A mesh body can only be modified with the commands of the Mesh tab.** In the Model tab, as soon as a mesh body (or one of its faces) is part of the selection, the Solids and Edit commands that would act on it are greyed out and their tooltip explains why; the shortcuts (`E`, `Shift`+`F`, `M`, `Del`…) show the same message, and *Move* and *Delete* are disabled in the context menu of the project tree. A sketch placed on a mesh is still possible, but its extrusion always creates a new body. Still usable: ready-made shapes, sketch, transfer of bodies, plane, import, section view, copy and export. To turn the mesh into a Model body, use *Edit › Convert to Model body* in the Mesh tab.
- **Sketch on hold**: during a sketch, clicking *Model* or *Mesh* interrupts it without losing it; the *Sketch* tab (“on hold”) resumes it exactly as it was. Only *Cancel* and *OK* close it.

![Mesh mode bars](images/en-GB/mesh-toolbar.jpg)

*The Mesh mode bars and the Selection group.*

### Selecting in a mesh

The **SELECTION** group sets what a click on a mesh body selects: *Whole body* (default: commands apply to the whole body), *Triangle*, *Region* (neighbouring faces whose normal stays within the angle given) or *Face group*. `Ctrl`+click adds or removes a region. Commands that work on faces (create a face group, create a bridge, place on a plane…) switch to face selection on their own. *Groups* shows the face groups in colour.

![Meshes menu](images/en-GB/mesh-menu-create.jpg)

*Meshes menu.*

![Prepare menu](images/en-GB/mesh-menu-prepare.jpg)

*Prepare menu.*

### Meshes

| Command | Purpose |
| --- | --- |
| Import a 3D object | **Single** command for **STEP** (`.step`, `.stp`: AP203, AP214, AP242, already in mm), **STL, OBJ and 3MF** files. The file is analysed: triangles connected to each other form an object, and each detected object is inserted as a **separate mesh body** (“Mesh 1”, “Mesh 2”…; a single object keeps the file name). Choose the **unit** of the original design (mm, cm, m, inches, feet) for STL, OBJ and 3MF, which do not store one. For a Fusion 360 design, export it as STEP first. |
| Convert to mesh | Converts a Model body (solid or surface) into a mesh body. Coarse, medium, fine or custom fineness (maximum edge length); the original body can be kept. |
| Section sketch | Creates a sketch containing the **section line** of the body cut by a plane (XY, XZ or YZ plane through the centre of the body, origin plane, selected face or construction plane, with an offset). Simplification reduces the number of points; the sketch opens so that you can draw the geometry you need. |

### Prepare

| Command | Purpose |
| --- | --- |
| Repair | *Close holes*, *Stitch and clean up* (vertex welding, duplicates, zero-area triangles, face orientation), *Close holes with smooth fill* or *Rebuild*: the body is re-voxelised into a closed solid (adjustable density and offset). |
| Detect face groups | Splits the body into groups from the **angle between neighbouring faces** (fast method) or into planar faces (precise method); groups smaller than the minimum area ratio join their neighbour. |
| Merge face groups | Merges the selected groups into one (selection mode *Face group*, `Ctrl`+click). |
| Create a face group | Creates a group with the selected faces. |

![Face groups and Repair panel](images/en-GB/mesh-groups.jpg)

*The face groups of the block in colour, and the Repair panel on the open sphere (1 hole).*

### Edit

![Mesh Edit menu](images/en-GB/mesh-menu-modify.jpg)

*Edit menu.*

![Relief from an image panel](images/en-GB/mesh-panel.jpg)

*The panel of a command: Relief from an image.*

| Command | Purpose |
| --- | --- |
| Remesh | Refines or coarsens the faces around a **target edge length** (*Refine ×2*, *Coarsen ×2* buttons), on the body or the selected faces; sharp edges are kept. |
| Simplify | Reduces the number of faces (proportion kept or number of faces) while preserving the shape and the edges. |
| Cut with a plane | *Trim* (keep one side), *Split the body* (two bodies) or *Split the faces* (two face groups); the *Flat* fill caps the cut to keep the body watertight. |
| Hollow | Hollows the body: thickness and direction (inside, outside, symmetrical). |
| Combine bodies | Unites the selected body with the tool bodies, subtracts the other bodies or keeps their common part (`Ctrl`+click); the bodies must be closed. |
| Smooth | Smooths rough areas: *Smooth* (preserves volume), *Laplacian* (stronger) or *Subdivide, then smooth* (rounded); strength and number of iterations. |
| Smooth edges | Softens the outline of the selected faces, or the open edges of the body. |
| Flip faces | Turns the selected faces (or the whole body) the other way round. |
| Fill holes | Deletes the selected faces and fills the hole with a refined, smoothed patch; with no selection, fills every hole in the body. |
| Create a bridge | Joins two regions on either side of a hole (click the first, `Ctrl`+click the second) with a strip of faces; the density sets the number of rows. |
| Place on a plane | Places the selected face on a plane (the body turns around the face, then slides to the plane); *Flip* turns it over. |
| Relief from an image | Relief (or engraving) based on the brightness of an **image** projected onto the selected faces or the body: distance, resolution, scale, rotation, offset, repetition in a grid, projection. |
| Separate | Separates unconnected areas into distinct bodies, detaches the selected faces, or makes a body of each face group. |
| Move / Rotate | Same manipulator as solids: arrows (axis), squares (plane), rings (rotation) or a distance typed along X, Y, Z; *Copy* box to move a copy. No intermediate panel. |
| Scale | Uniform or per-axis scaling, from the body centre, the centre of its base or the origin. |
| Delete `Del` | Deletes the selected faces; with no face selected, deletes the selected bodies. |
| Convert to solid | Converts a **closed** mesh body into a solid (a Solids mode body); the command now has its icon in the Mesh bar (*Facets* method, or *Prismatic*, which flattens planar face groups exactly). An open mesh is refused: repair it first. |

![Relief from an image](images/en-GB/mesh-texture.jpg)

*Relief from an image: a raised chequerboard on top of the block.*

## 10. References, Import, Inspect

- **Plane**: creates a construction plane on the selected face or plane; otherwise, choose the origin plane on the origin. The plane is then positioned **like a body**: arrows (move along an axis), squares (move within a plane), rings (rotate) or a distance typed along X, Y or Z; the “⋯” button opens the translation and rotation values. Copying is reserved for bodies.
- **Image**: imports a reference image. **3D object**: now found in the [Mesh](#9-mesh-mode) tab, command *Import a 3D object*. **SVG drawing**: imports an SVG vector drawing.
- **Section**: creates a **visual section plane** from the selected origin plane, construction plane or planar face. The cut is applied as a preview; the arrow perpendicular to the plane, the panel and the floating input set the offset (a negative value is accepted) and the panel button flips the hidden side; *OK* creates the plane, *Cancel* or `Esc` creates nothing. It is a display effect only: objects, history, measurements and exports remain those of the whole scene. The section of closed solids is covered by a yellow and black hatched surface (not a real face: it cannot be selected nor used as a sketch support). The hidden part no longer exists for the mouse: a click goes through it and reaches what is visible behind (inner faces, enclosed bodies), and every command remains usable. Planes are listed in the browser, *Section planes* group: eye to show or hide (one active plane at a time), double-click to edit, right-click to edit, rename or delete. The plane follows its source plane if it moves; if the source is deleted, the section plane keeps its last position. With no plane selected, the button hides the active plane.

## 11. The project tree

![Project tree](images/en-GB/navigator.jpg)

*The project tree.*

![Object context menu](images/en-GB/context-menu.jpg)

*Right-click on an object.*

- The project tree lists the document settings, the origin, the bodies, the sketches, the planes and the images; the eye hides or shows an object.
- **Right-clicking** an object offers: Move, **Convert to solid** (closed mesh bodies only), Copy, Paste and Delete (right-click export is reserved for solids).
- The scroll bar only appears when you hover over the project tree.

## 12. Steps

![Steps menu](images/en-GB/history-menu.jpg)

*Right-click in the list of steps: merge the selection.*

- Each step is a line. **Right-click › Edit** (or double-click) reopens the original command's parameters in the options panel (for example the radius, wall thickness and height of a tube): the whole model, following steps included, is recalculated live on screen. **Confirm** or `Enter` applies the change and replays all the following steps, without losing any step or creating a branch; `Esc` discards it.
- **Incompatible change**: if a following step can no longer be recalculated (body gone, edge not found, overlapping chamfers…), the panel names the first step at fault and the reason, confirming is blocked and the history stays exactly as it was. Undone or merged steps cannot be edited.
- `Ctrl`+`Z` / `Ctrl`+`Y` undo and redo. Undoing a command that had hidden its sketch shows it again.
- **Right-click**: *Merge selection* (at least two consecutive commands ticked; right-clicking a command ticks it), *Edit*, *Deselect all*.

## 13. Project menu: parameters

![Parameters manager](images/en-GB/parameters.jpg)

*Project › Parameters: the Name / Value table of the displayed project.*

- **Add**: the *+* button creates a row (name, value, unit). The name starts with a letter (accents allowed: `Thickness`, `Épaisseur`), has no space, and is neither a reserved name (`pi`, `sin`, `mm`…) nor already taken, including by a local sketch parameter. The value is a number or an expression (`Width/2 + 5 mm`).
- **Edit**: double-click the name or value of a confirmed row. Renaming does not change the geometry: fields show the new name and sketch dimensions are updated. Changing the unit keeps the quantity (120 mm becomes 12 cm). Changing the value recomputes every linked step.
- **Usage**: each row shows how many steps use it; click the number to list them.
- **Delete**: *×*. If the parameter is used, a warning lists the steps concerned; once confirmed they are flagged as errors (“parameter deleted”), never replaced by zero, and keep their last valid result.
- **Apply**: a single transaction. If a step can no longer be computed (for example a wall thicker than the part), nothing is changed and the message names the step at fault and the steps blocked downstream.
- **Using a parameter**: type `=Name` (or `=Name/2 + 5 mm`) in a length, angle or number field, *at creation* (floating input, including width, length and radius while drawing a shape (except a box on an oblique plane), options panel, height or depth in the extrusion panel, radius, distances and angle in the Fillet / Chamfer panel, depth, diameters and angles in the Drill panel, including the height of a box or cylinder) as well as in right-click › *Edit*. The object carries the resolved value and its link in a single step (*=* badge); the 3D handle of a linked field cannot be dragged. A length parameter does not go into an angle field, and vice versa. **Not yet**: commands whose field has no equivalent in the step editor: a message says so, enter a fixed value then link it with *Edit*. In a sketch dimension, write the parameter name directly.

> **Tip** · Undo (`Ctrl`+`Z`) reverts a parameter change like any other step. Limit: on bodies still computed by the older engine (*Mesh* tag in the tree), the edges of a fillet or chamfer are remembered by their coordinates; a parameter that moves them can change the result, but a warning appears when the fillet can no longer be sure to find its edges. On bodies of the new kernel, edges are found by name.

## 14. Projects and exports

![File menu](images/en-GB/export.jpg)

*The File menu.*

- **New** (`Ctrl`+`N`), **Open** (`Ctrl`+`O`), **Save** (`Ctrl`+`S`), **Save as**: projects in the `.forma.json` format.
- **Exit** (`Alt`+`F4`), the last entry of the File menu: closes the program. If there are unsaved changes, the confirmation window described below is shown.
- **Export as STL** (binary), **as OBJ** or **as STEP** (ISO 10303-21, in mm: exact surfaces and body names for parts computed by the new kernel, faceted solid for the others: the project tree tags the bodies concerned with a *Mesh* label, and a message asks for confirmation before a STEP export that contains some): the selection if objects are selected, otherwise the whole visible scene. The file is named after the first selected object, otherwise the saved project, otherwise *scene-forma*. **Right-clicking a solid** (not a mesh or a sketch) also offers Export STL, Export OBJ and Export STEP (the whole selection if the solid is part of it).

> **Tip** · Exported coordinates are in millimetres, in the coordinate system of the scene, whatever the unit shown. Curved shapes that have not been edited (sphere, cylinder, cone, torus, coil, pipe) are exported at the [export precision](#preferences) chosen in Preferences.

### Project tabs

- **New project** (or **+** to the right of the tabs) opens a blank project in a new tab; the current project stays open in its own tab.
- **Open** places the project in a new tab. If the tab displayed is blank, it is reused; if the file is already open, its tab is simply displayed.
- Click a tab to display it: each project keeps its history, undo / redo and its sketch in progress.
- The **orange dot** in a tab (and next to the project name) shows unsaved changes. Changing the view or the panels does not count as a change.
- **×** closes the tab; you are asked to confirm if it is not saved.

### Closing the program

If an open project is not saved, the window's close button does not close the program: a window lists the projects concerned and offers *Save and quit* (when only the displayed project is concerned), *Quit without saving* or *Cancel*. To save the other projects, display their tab, then `Ctrl`+`S`.

**File › Exit** and `Alt`+`F4` follow the same path as the window’s close button, even when the cursor is in an input field.

## 15. Keyboard shortcuts

Single-letter shortcuts are ignored while the cursor is in an input field or a window is open. An unavailable command does nothing and its reason appears in the status bar. On an AZERTY keyboard, letters follow the keyboard layout; `AltGr`+letter (`€`, `@`…) never triggers a command. Reserved for later (inactive): `Alt`+`A`, `Alt`+`T`, `Ctrl`+`M`. Unchanged: `Alt`+`F4`, `F1`, `Esc`, `Enter`, `Tab`.

### Model mode (outside a sketch)

| Shortcut | Action |
| --- | --- |
| `Ctrl`+`N` / `Ctrl`+`O` / `Ctrl`+`S` | New / Open / Save |
| `Ctrl`+`Shift`+`E` | Export: opens the File menu on the export entries |
| `Ctrl`+`Z` / `Ctrl`+`Y` | Undo / Redo |
| `Ctrl`+`T` | Show or hide the project tree |
| `Ctrl`+`Shift`+`P` | Project › Parameters |
| `S` | New sketch |
| `E` | Extrude (Push / pull); in the panel, ticks or unticks Push / pull |
| `P` | Extrude in Cut mode |
| `Shift`+`R` | Revolve |
| `B` | Sweep |
| `Shift`+`L` | Loft |
| `H` | Hole |
| `Shift`+`F` | Chamfer, Fillet box ticked |
| `Shift`+`C` | Chamfer (chamfer) |
| `Shift`+`H` | Shell |
| `Shift`+`D` | Draft a face |
| `Alt`+`L` / `Alt`+`C` | Rectangular / circular pattern |
| `M` | Mirror copy |
| `Alt`+`P` | Construction plane |
| `Alt`+`U` / `Alt`+`S` / `Alt`+`I` | Combine: Join / Subtract / Intersect |
| `Ctrl`+`Shift`+`X` | Section view (on / off) |
| `0 (numpad)` | Isometric view |
| `F` | Zoom to fit: frames the visible objects |
| `W` | Next display mode |
| `Delete` | Delete the selected object (in Mesh mode: the selected faces, otherwise the body) |

### Sketch editor

| Shortcut | Action |
| --- | --- |
| `L` | Line |
| `R` | 2-point rectangle |
| `C` | Centre-and-radius circle |
| `A` | Centre arc |
| `Shift`+`S` | Interpolating spline |
| `K` | Opens the Constraints menu (applies nothing by itself) |
| `D` | Dimension |
| `Ctrl`+`Z` / `Ctrl`+`Y` / `Ctrl`+`C` / `Ctrl`+`V` | Undo, redo, copy, paste |

### Mesh mode

Only `Del` is kept.

### AI control

An assistant compatible with MCP (*Model Context Protocol*), such as Claude Code, GitHub Copilot (VS Code), Cursor, OpenAI Codex, Gemini CLI, Mistral Vibe or Grok Build, can model in Forma.3D: parameters; sketches on a plane or a face, with constraints and dimensions; all the solid and editing commands (extrude, revolve, sweep, loft, drill, repeat, mirror copy, fillet, chamfer, hollow, combine, cut…); the Mesh mode commands; editing history steps; opening, saving, importing and exporting files; pictures of the 3D view to check its work. Each modelling action creates an ordinary history step that you can edit by hand. A step that cannot be computed is undone; nothing runs while a sketch or a command is open; an existing file is replaced only on request. The program itself makes no AI calls.

**Installing the agent**: after the language choice, the installer (.exe) offers to install the AI agent. It asks which working folder to copy it into (by default “Documents\\Forma Studio Agent”, about 100 MB) and **which AI clients to set up**, with several choices possible: Claude Code / Claude Desktop, GitHub Copilot (VS Code), Cursor, OpenAI Codex, Gemini CLI, Mistral Vibe, Grok Build. It copies the MCP server, a portable Node.js, the manual, a `Projets` folder and, for each ticked client only, the “forma3d-modeler” agent and the server declaration: `.claude/`, `.mcp.json` and `claude_desktop_config.json` (Claude), `.github/` and `.vscode/mcp.json` (Copilot), `.cursor/` (Cursor), `.codex/config.toml` (Codex), `.gemini/settings.json` and `GEMINI.md` (Gemini CLI), `.vibe/config.toml` (Vibe), `.grok/config.toml` (Grok Build), with `AGENTS.md` and the `.agents/skills` skills for the clients that read them. Your choice is kept on an update; running the installer again and unticking a client removes its files. Forma Studio then starts with its server available; if it is closed, the server restarts it. To use it with Claude Code, open a terminal in that folder and run `claude`.

**With GitHub Copilot**: open the agent folder in VS Code (GitHub Copilot Chat extension), switch the Chat view to Agent mode, start the “forma3d” server (“MCP: List Servers” command) and trust it, then pick the “forma3d-modeler” agent in the agent picker. The Copilot version is generated from the Claude one; its behavior depends on the model chosen in Copilot.

**With Cursor**: open the agent folder in Cursor. It finds the server declaration (`.cursor/mcp.json`), the “forma3d-modeler” subagent (`.cursor/agents/`), the instructions (`AGENTS.md`) and the skills (`.agents/skills`). Open Cursor's settings, MCP section, and enable the “forma3d” server; then, in the chat in Agent mode, ask for a part or invoke the “forma3d-modeler” subagent. This setup follows Cursor's documentation and guides but has not been tried with it.

**With Codex, Gemini CLI, Mistral Vibe or Grok Build**: GPT, Gemini, Mistral and Grok are models; what matters is the command-line client that runs them. These four clients read the folder's instructions (`AGENTS.md`, or `GEMINI.md` for Gemini), so none of them needs a dedicated agent: these files hold the full instructions of the “forma3d-modeler” agent. The skills are in `.agents/skills`; if the client does not load them, the instructions tell it to read `.agents/skills/forma3d-mcp/SKILL.md` before modeling. In every case, start the client from the agent folder. These configurations follow each client's documentation but have not been tried with each one.

#### OpenAI Codex

- Server configuration: `.codex/config.toml` (`[mcp_servers.forma3d]` table). Codex only loads a folder's configuration if you have trusted the folder.
- Instructions: `AGENTS.md`; skills: `.agents/skills`, loaded by Codex.
- Run `codex` in the agent folder, then type `/mcp`: the “forma3d” server should appear connected, with its tools.

#### Gemini CLI

- Server configuration: `.gemini/settings.json` (`mcpServers` key). Instructions: `GEMINI.md`.
- Run `gemini` in the agent folder, then `/mcp` to check that “forma3d” is connected.
- Automatic loading of the skills is not verified: the instructions ask to read `forma3d-mcp/SKILL.md` before modeling.
- Google states that Gemini CLI is replaced by Antigravity CLI for some accounts since 18 June 2026: that client keeps its configuration elsewhere, and the installer does not prepare it.

#### Mistral Vibe

- Server configuration: `.vibe/config.toml` (`[[mcp_servers]]` entry, `transport = "stdio"`). Instructions: `AGENTS.md`; skills: `.agents/skills`.
- Vibe only loads a folder's configuration, instructions and skills if you have trusted the folder.
- Run `vibe` in the agent folder; the `/mcp` command lists the servers and lets you enable or hide them.

#### Grok Build

- Server configuration: `.grok/config.toml` (`[mcp_servers.forma3d]` table). Instructions: `AGENTS.md` (whether Grok Build reads it is not verified).
- Run `grok` in the agent folder; `grok mcp list` shows the declared servers and `grok mcp doctor forma3d` diagnoses the connection.
- Loading of the skills is not verified: the instructions ask to read `forma3d-mcp/SKILL.md` before modeling.

Enabling the agent opens a local debugging port (127.0.0.1:9333) that programs on this computer can use. To disable it, delete the `agent.txt` file in the Forma Studio installation folder; uninstalling also removes the agent and keeps the `Projets` folder. The MSI package does not install the agent.

Limits: the sketch editing tools (trim, extend, offset, mirror, edge projection) and the display preferences cannot be controlled: the assistant supplies the final outline directly.

## 16. Help, Preferences and About

![Help menu](images/en-GB/menu-help.jpg)

*The “Help” menu.*

![About window](images/en-GB/about.jpg)

*The About window.*

The **Help** menu opens this manual (*Manual*, `F1`), in the language of the interface, and the *About* window, which shows the name of the program, its version number and the date of the installed build.

### Preferences

*File › Preferences* sets:

- the **interface language**: French, British English or American English. The new language applies when the interface restarts: the *Restart the interface* button does it at once, if every project is saved. At first, the language is the one chosen at installation (*.exe* installer), otherwise that of Windows;
- the **length unit**: millimetres (metric system) or inches (imperial system), like the **mm / in** toggle at the top right of the view. The change applies at once;
- the **curved surface display quality**: low (faster), medium or high (smoother). Spheres, cylinders, cones, tori, coils and pipes are refined automatically as you zoom in and lightened as you zoom out, so that their outline stays smooth without slowing the view down. Only the display changes;
- the **STL, OBJ and STEP export precision**: maximum deviation between the exported facets and the exact curved surfaces (standard 0.05 mm, fine 0.01 mm, very fine 0.002 mm), independent of the display quality.
- the **minimum sketch grid step** (from 0.001 mm to 10 mm), shared by all sketches and all projects.

> **Tip** · The model is always calculated and saved in millimetres: switching from one unit to the other changes no part. In a sketch, a number you type is read in the unit shown; an expression that uses parameters (“width / 2”) is still calculated in millimetres.
