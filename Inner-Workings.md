# Circular List

The circular is a collection of nodes. Each node has 3 properties:

1) data - contain the location of the image to download from (http://@2@.@@@.@3.2@1/ao-nang-tossed-icecream.jpg)
The data is fed into javascript's Image object, and then later have CSS's download the image into the background.

2) next reference - keep track of which node is after this node.

3) previous reference - keeps track of which node is before this node.

Each node present the pictorial. The pictorial is simply a large image that the user have uploaded onto the backend server. The pictorial is an image that's larger than 1600 by 1200. 

The nodes are connected through two pointers. Node A's next references Node B. Node B's previous references Node A. 

Hence the Circular List is a data representation of our slide show. The node that is being displayed gives its data (image location) to be downloaded. When we click on the next/previous button, we call the CircularList's interface functions to traverse through the slide show.

Circular List's interface:

insert
remove
stepPrev
stepNext 

