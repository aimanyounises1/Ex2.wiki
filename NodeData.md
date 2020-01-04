# parameters:

int Key: the id of the node
int tag: for algorithms uses
int weight: for algorithms uses
String info : for algorithms uses
Point3D p: location of the node


# Methods:

**NodeData(Point3D p) :** a constructer which gives us an id automatically and we set the location of the node
**NodeData(int id,Point3D p) :** a constructer which lets us decide the id of the node and location

**NodeData(NodeData other)** :copy constructer

and we have basic getters/setters for our paramets and a toString fucntion to print the nodes id
