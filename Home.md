# Welcome to the Dialog-System wiki!

## how to create a basic dialog
`/data modify storage dialog:characters Name set value [{dialog:"Text!",dialog_type:"basic",id:"SampleID"}]`

see also dialog type [basic](https://github.com/LogPigs/Dialog-System/wiki/Dialog-Types#basic)

## how to edit dialog
`/data modify storage dialog:characters Name[{id:"Sample Id"}].dialog set value "New Sample Text"`

## how to create a dialog that lead into a dialog
`/data modify storage dialog:characters Name set value [{dialog:"Text!",dialog_type:"basic_next",id:"SampleID",next:{name:"Name",id:"NextID"}}]`

see also dialog type [basic_next](https://github.com/LogPigs/Dialog-System/wiki/Dialog-Types#basic_next)

## to add more dialog
`/data modify storage dialog:characters Name append value {dialog:"Text!",dialog_type:"basic",id:"NextID"}`

## how to create choice dialog
`/data modify storage dialog:characters Name set value [{dialog:"Text!",dialog_type:"choice",id:"SampleID",options:{1:{dialog:"text 1",next:{name:"Name",id:"NextID"}},2:{dialog:"text 2",next:{name:"Name",id:"NextID"}}}}]`

see also dialog type [choice](https://github.com/LogPigs/Dialog-System/wiki/Dialog-Types#choice)
