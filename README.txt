Crossing Number Benchmark Dataset

This repository contains benchmark instances for the crossing number problem. Specifically, all of these instances have known optimal crossing numbers. They have been collected from results which are summarized in the below survey which also contains references to the original proofs:

Kieran Clancy, Michael Haythorpe, Alex Newcombe, A survey of graphs with known or bounded crossing numbers,  Austral. J. Comb., 78(2) (2019), 209--296.

The instances are provided in both edge list and GraphML file formats, within the corresponding directories benchmark_set_gml and benchmark_set_el.

Each instance is named as TYPE_VERTS_EDGES_CR where:
	-VERTS number of vertices.
	-EDGES number of edges.
	-CR known crossing number.
	-TYPE is one of C4_#,C5_#,C6_#,C7_#,CI#,CM#,CP#,GP#,JP#,MI#,SI#,SP#, and # denotes an index only used for ordering the 	instances in increasing size. The types are:
		-C4_# Cartesian product of one of the four vertex-graphs with paths, cycles and stars of increasing size.
		-C5_# Cartesian product of one of the five vertex-graphs with paths, cycles and stars of increasing size.
		-C6_# Cartesian product of one of the six vertex-graphs with paths, cycles and stars of increasing size.
		-C7_# Cartesian product of one of the seven vertex-graphs with paths, cycles and stars of increasing size.
		-CI# Circulant graphs.
		-CM# Complete multipartite graphs.
		-CP# Other Cartesian products.
		-GP# Generalized Petersen graphs.
		-JP# Join products.
		-MI# Miscellaneous graph families.
		-SI# Extended Sierpinski graphs.
		-SP# Strong Products.
		
		