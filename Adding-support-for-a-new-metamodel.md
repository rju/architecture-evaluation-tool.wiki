Lets assume that you want to add support for a new metamodel, so that models modeled with that metamodel can be analysed. Here is a short description how to do exactly that.

# Decide Plain or Modular Hypergraph

A hypergraph comprises a set of node and a set of hyperedges connecting these nodes. A modular hypergraph groups nodes into modules. For the modules, they do not intersect each other, and each node is then member of one module. 

Before you can start you must decide which mapping suits you most. Plain hypergraphs can only be analyzed for size and complexity, while cohesion and coupling require modular hypergraphs.

# Create a Mapping

Define your mapping. Make clear which class of your metamodel should be represented in the hypergraph. What will become a
* Node
* Module
* Hyperedge
And what will be ignored.

# Start Writing your Hypergraph Mapping

Lets assume your metamodel is named `PizzaMetamodel` and it is used to describe pizzas.

1. Create a package under `de.cau.cs.se.software.evaluation.transfromation` named `pizza`
1. Create a transformation class (preferably an Xtend class) `TransformationPizzMetamodelToHypergraph` and place it in that package inheriting from `AbstractTransformation`
1. Open that class and set the source type `S` to the source metamodels root class and the target type `T` to the target model root class which is either `Hypergraph` or `ModularHypergraph` (see `TransformationGecoMegamodelToHypergraph` for reference).
1. Create all necessary methods and constructors.
1. Write your mapping. Please use result as the result object for your transformation and end your transformation with return result (see `TransformationGecoMegamodelToHypergraph` for reference).

Now your mapping is in place, but you want to execute your transformation and you want to execute the metrics.

# Writing an Analysis Job

1. Go to the jobs package and create a `PizzaMetamodelAnalysisJob` class which should extend `AbstractHypergraphAnalysisJob`.
1. Your new job should have a constructor and a method run. See `GecoMegamodelAnalysisJob` for reference.
1. The open the in commands the xtend class `ModelAnalysisHandler`, and add for your file type the job execution invocation similar to that of `geco`.

# Time to Test

Now you might run your new addition.