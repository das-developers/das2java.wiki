"Granny Strings" are from IDL are supported, so !A will move the pen up, and !N will return to its original level.  Over the years support for additional controls has been added, namely some support for HTML, like &lt;br&gt;, and LaTeX is planned.  
Color control strings are added which can modify the graphics context.  And beyond that, Java/Jython codes can be plugged in which allows any customization.

A table of example control strings and their rendering follows.

| Label Text      |      codes used      |  Rendering      |
|-----------------|:---------------------|:---------------:|
| cm!A2    |  !A is shift up | <img src='image/granny/cm_A2_.png'> |
| cm!A2!nSM!BX!n    |  !n is return, !B is shift down | <img src='image/granny/cm_A2_nSM_BX_n.png'> |
| Bulk!cFlow   |  !c is newline | <img src='image/granny/Bulk_cFlow.png'> |
| Bulk&lt;br&gt;Flow | &lt;br&gt; is also newline | <img src='image/granny/BulkltbrgtFlow.png'> |
| Flow !(color;blue)Positive!(color) !(color;red)Negative!(color)  | colors, note no argument<br>returns to default color | <img src='image/granny/Flow_color_Positive_Negative.png'> |
| !(color;SaddleBrown)&amp;#9608;!(color) Brown Points | Unicode block used,<br>to show color<br><a href='http://etetoolkit.org/docs/2.3/_images/svg_colors.png'>SVG Colors</a> | <img src='image/granny/__color_SaddleBrown___9608___color__Brown_Points.png'> |
| &amp;Delta;M Parameter | HTML Entities <a href='https://unicodelookup.com/#greek/1' target='_blank'>Table</a> | <img src='image/granny/_Delta_M_Parameter.png'> |
| &amp;#9742; 555-1212 | HTML Entities | <img src='image/granny/__9742__555_1212.png'> |