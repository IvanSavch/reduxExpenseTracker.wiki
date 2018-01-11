# Object flows

These diagrams show the structure of objects in the store and how those
structures change as actions are dispatched.

Common parameters (`args`, `cache`, `headers`, `network`) are abbreviated to
`a/c/h/n`.

To regenerate these charts see [Help](flows/Help).

## Read

Simplest request flow to read an object:

![](flows/read1.png)

We can request the object again when in any state:

![](flows/read2.png)

## Update

Update flow to change an object:

![](flows/update.png)

## Delete

Delete flow:

![](flows/delete.png)
