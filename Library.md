#  Essential Structure Library of Mobi 
##  ProteinModels 
Proteins are represented by ProteinModels class. ProteinModels extends Protein class adding new features for an easier model loading. As for Protein class, a ProteinModels can be loaded from a pdb file but the difference is that ProteinModels load all models or part of them. This class load also rototranslated models, amino acid sequence from the pdb file, save on files loaded models and save models rototranslated. 

### Easy use
`
PdbLoader pl(inFile);

ProteinModels prot;

prot.load(pl);
`