== Dynamic Vector ==

<uml>
skinparam classAttributeIconSize 0

class DPoint {
    +x : double
    +y : double
}

class DynamicVector {
    -pos : DPoint
    -mag : DPoint

    +DynamicVector(fromX:double, fromY:double, toX:double, toY:double)
    +DynamicVector(copyFrom:DynamicVector)

    +getX() : double
    +getY() : double
    +getEndX() : double
    +getEndY() : double
    +getMagnitude() : double

    +translateVect(dX:double, dY:double) : DynamicVector&
    +translateVect() : DynamicVector&
    +scaleVectTo(val: double) : DynamicVector&
    +flipMirror() : DynamicVector&
    +flipNormal(clockwise: bool) : DynamicVector&
    +flipLeft() : DynamicVector&
    +flipRight() : DynamicVector&
}

</uml>


The Dynamic Vector class is a lightweight class capable of representing and performing transformations on Euclidean (geometric) vectors. It is a very useful class for certain descriptive tasks, and generally performs better than the associated trigonometric approach.


=== Basic representation and usage ===

(todo: pic of vector, start, end)

A vector has an '''origin''' and a '''magnitude''. The magnitude has an '''x-component''' and a '''y-component'''. This describes where the vector is located and where it is pointing. In our experience, it is easier to construct a vector by specifying its '''start''' and '''end''' points. The start is equal to the origin. The end point is equal to the origin plus the magnitude. Thus, you could declare the vector in the above image using:

<syntaxhighlight lang="cpp">
DynamicVector myVect(2,3 , 5,7);
</syntaxhighlight>

A Dynamic Vector can also be declared as a copy of another vector:

<syntaxhighlight lang="cpp">
DynamicVector anotherVect(myVect);
</syntaxhighlight>

After declaring a vector, you can access its start and end points by component. You can also access the '''magnitude''' ---but only in its "combined" form, which tells you '''how far''' the end point is from the origin. In our example above, myVect has a magnitude of 5. The magnitude basically tells you "how far" the vector points in the given direction. 

<syntaxhighlight lang="cpp">
//todo: sample code using "get", etc.
</syntaxhighlight>