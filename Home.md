# **Welcome to the ontology-change-plugin wiki!**

Protégé is the most used ontology editors nowadays, being a powerful tool both for companies and universities. This plug-in was designed for it to perform Belief Change operations on ontologies.
If you still haven't installed Protégé and would like to do so, you can go to [Protégé download page](http://protege.stanford.edu/products.php#desktop-protege) and follow the instructions.

## The plug-in

The plug-in is a jar file you need to add to the folder plugins of Protégé main folder.
The next time you run Protégé, the plug-in will be loaded. If you are already running Protégé, you should save your files and restart it to be able to use the plug-in.

## Using it

The plug-in appears under the labels Contraction and Revision on the menu Window - View - Misc views.

After you have your ontology, you just select from the menu the desired operation (contraction or revision) and, with the small black ball that appears, click on the ontology on which you want to perform changes.

Let's explain how it works through a simple example applying Contraction. Revision will be analogous, as both operations have the same graphical interface structure. Suppose you want to build an ontology asserting a class FlyingAnimal and setting Bird as a subclass of FlyingAnimal and Penguin as a subclass of Bird. In addition, you want Tweety to be a member of Penguin. By doing so, you get the following ontology representation:

http://review-and-contract.googlecode.com/files/Ontology.jpeg' align='middle' width='320' height='300' />

We go to the menu Window - View - Misc views, select Contraction and then the ontology we built. The plug-in appears under the label Contraction and, on its bottom, there is a blank editor. That's where we write the information we want to contract from the ontology, using the Manchester OWL Syntax. If you don't know what it is about, you can check the respective [W3C wiki](https://www.w3.org/2007/OWL/wiki/ManchesterSyntax) and a also the [paper](http://webont.org/owled/2006/acceptedLong/submission_9.pdf) that published it.

Suppose that in our ontology we don't want penguins to be represented as flying animals. So, we should contract the information that Penguin is a subclass of FlyingAnimal. We write "Penguin SubClassOf FlyingAnimal" and click the button Next. Before clicking Next, it should be like this:

http://review-and-contract.googlecode.com/files/contraction-colon.jpeg' align='middle' width='280' height='330' />

Note that SubClassOf: is underlined red as a syntax error. It's due to the colon. However, the internal interpreter of the syntax only accepts it with colon. Thus, for instance you can ignore this warning. As we click Next, the plug-in returns the kernel set of the belief base representing the ontology in regard of the information chosen to be retracted. We now choose one information of each element of the kernel set and click Finish.

In our case, the kernel set has only one element with the following information: Bird as a subclass of FlyingAnimal and Penguin as a subclass of Bird. We may realize that penguins are really birds and that not all birds fly. So, we choose to eliminate the information Bird subclass of FlyingAnimal, like this:

http://review-and-contract.googlecode.com/files/KernelCont.jpeg' align='middle' width='900' height='280' />

As we click Finish, the ontology will be contracted accordingly. In our case, it will appear this way:

http://review-and-contract.googlecode.com/files/OntContracted.jpeg' align='middle' width='340' height='300' />
