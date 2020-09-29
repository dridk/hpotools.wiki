
hpotools download <optional url> 

- hpotools init -db /home/truc/path.db 

- hpotools terms -parent=<HPOTerm> -name -depth=4 -showtree 
- hpotools genes -terms=term1, term2, term3 --set = union / intersection 
- hpotools diseases -terms=term1, term2, term3

- hpotools distance -first <HPOterm> -second <HpoTerm>  -metrics=resnik
- hpotools lca -first <HPOterm> -second <HpoTerm>  # Last common ancestor 
- hpotools matrix -first a.txt -second b.txt  # HPO matrix 



