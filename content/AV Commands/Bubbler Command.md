---
type: AutoCADCommand
commandName: Bubbler
blurb: Place reference bubbles in pairs
aliases:
  - Bubbler
tags:
  - AutoCADCommand
cmdAliases: 
categories:
  - Bubbles
dwgtypes:
  - "[[AV-300 - Functional]]"
---
# Bubbler
Place reference [[Drawing Traversal Bubble|bubbles]] in pairs

---
## Use
Sometimes, on the smallest of jobs, the entirety of a system drawing fits on a single page.
On larger jobs, however, it is inevitable that components which need to be connected will be placed on different pages.
In order to connect these components, there must be some means of routing cables from one drawing to another.
Functional reference bubbles accomplish this.

#todo Share this note about functional frames. it seems useful
>[!NOTE]
>Bubbles require [[LayoutFrame|frames]]

---
## Procedure
![[Bubble.png|FloatRight]]


<span class=cmdPrompt>Point where the first bubble should be placed:</span>
>Specify the location for the first bubble.

 <span class=cmdPrompt>Point where the second bubble should be placed</span>
 >Specify the location for the second bubble.


As you place the bubble, you will have a ghost-y preview of the bubble, which will assist in accurate placement.
After you place the second bubble, the bubbles will be placed on the layer "AVG_Wire_ID_Anchor".

Bubbles can also be placed as part of the [[SingleCable Command|SingleCable]] & [[MultiCable Command|MultiCable]] commands.

---
#todo move this section into its own file
## Labelling
The bubble block contains 2 attributes, "TAG" which is on the top, and "DWGNUM" which is on the bottom.
Both of these attributes are automatically filled in, and should NEVER be changed manually by the user.
<dl>
	<dt>TAG</dt>
	<dd>Each pair of bubbles will automatically get the next available bubble letter (ignoring "i" and "o").
		If 24 bubbles have been placed, the tool will start creating labels with 2 letters.
		In order to require the use of 3 letters, you would need to create a total of 601 bubbles.  This is unlikely to ever occur.
		</dd>
	<dt>DWGNUM</dt>
	<dd>If one bubble is placed in the drawings "AV-301" and the other in "AV-302", the bubble placed in "AV-301" will have "AV-302" in the lower half,
		and vice-versa</dd>
</dl>

## Things you should NEVER do to bubble blocks
#todo Move this into [[Drawing Traversal Bubble]]
- Manually edit the attribute information.
- Move a bubble from one funcframe to another.
- Delete a bubble without deleting it's sibling.
- Delete a bubble without deleting the cables that hit it.
- Copy a bubble.  Use [[FuncCopy Command|FuncCopy]] instead.


## Things you probably want to do with the bubbles
#todo Move this into [[Drawing Traversal Bubble]]
- Route [[SingleCable Command|single-]] or [[MultiCable Command|multi-cables]] through them.
- [[LinkBubbles Command|Link]] the bubble to it's sibling.
- [[BubbleLabel Command|Label]] the bubble.
- Bring bubbles to the [[BubblesToFront Command|front]].
- [[DwgNumSwap Command|Rename]] layout names, and the bubbles that live in them.
- [[BubbleFix Command|Fix]] the drawing number references on moved bubbles.


