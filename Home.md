# Welcome to the Dialog-System wiki!


## how to create a basic dialog
`/data modify storage dialog:characters Name set value [{dialog:"Text!",dialog_type:"basic",id:"SampleID"}]`

## how to edit dialog
`/data modify storage dialog:characters Name[{id:"Sample Id"}].dialog set value "New Sample Text"`

## how to create a dialog that lead into a dialog
`/data modify storage dialog:characters Name set value [{dialog:"Text!",dialog_type:"basic_next",id:"SampleID",next:{name:"Name",id:"NextID"}}]`

## to add more dialog
`/data modify storage dialog:characters Name append value {dialog:"Text!",dialog_type:"basic",id:"NextID"}`

## how to open a dialog
`/function dialog:control/enter_dialog {name:"Name",id:"SampleID"}`

## how to create a interation entity that opens a dialog
this is most useful with axiom

w is the width of the interaction and h is the height

`/function npc_dialog:admin/summon_interaction {name:"name",id:"SampleID",w:"1",h:"1"}`