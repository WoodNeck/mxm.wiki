This document describes Rating object.

= Rating = 
* attributes
{| class="wikitable"
|-
! Attribute !! Type !! Description
|-
| id || int || rating's id
|-
| author || int || author's id
|-
| created_time || DateTime || dateTime when the rating is created
|-
| stars || int || number of stars the author evaluated
|- 
| mxm || id || the id of mxm where the rating is evaluated
|}

* JSON format
    {
        "id": int,
        "author" : int,
        "created_time": dateTime,
        "stars": int,
        "mxm": int
    }
** example
    {
        "id": 1,
        "author": 1,
        "created_time": "2018-05-03T08:18:39.099083Z",
        "stars": 4,
        "mxm" : 2
    }