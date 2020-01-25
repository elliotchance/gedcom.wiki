There are several functions available that handle different kinds of merging:

- MergeNodes(left, right Node) Node: returns a new node that merges children from both nodes.

- MergeNodeSlices(left, right Nodes, mergeFn MergeFunction) Nodes: merges two slices based on the mergeFn. This allows more advanced merging when dealing with slices of nodes.

- MergeDocuments(left, right *Document, mergeFn MergeFunction) *Document: creates a new document with their respective nodes merged. You can use IndividualBySurroundingSimilarityMergeFunction with this to merge individuals, rather than just appending them all.

The MergeFunction is a type that can be received in some of the merging functions. The closure determines if two nodes should be merged and what the result would be. Alternatively it can also describe when two nodes should not be merged.

You may certainly create your own MergeFunction, but there are some that are already included:

- IndividualBySurroundingSimilarityMergeFunction creates a MergeFunction that will merge individuals if their surrounding similarity is at least minimumSimilarity.

- EqualityMergeFunction is a MergeFunction that will return a merged node if the node are considered equal (with Equals).