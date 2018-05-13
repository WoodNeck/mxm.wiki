This document describes Tag object.

= Clothes = 
* attributes
{| class="wikitable"
|-
! Attribute !! Type !! Description
|-
| type || string || type this tag represents. one of {"Color", "Season", "Texture", "Category"}
|-
| content || string || type attribute of the clothes this tag is tagged
|}

* JSON format
    {
        "type": string,
        "content": string
    }
** example
    {
        "type": "Color",
        "content": "blue"
    }