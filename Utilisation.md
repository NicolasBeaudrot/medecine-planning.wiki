Avant de lancer l'outil, il faut ouvrir le fichier **Contraintes.csv** qui se situe dans le répertoire Resources.

La première ligne de ce fichier correspond aux personnes qui vont participer au planning. 

Exemple:

`InterneGap1_1;InterneGap1_2;InternGap2_1;InternGap2_2;InternGap4;InternGap5;InternGap7;InternGap8;InternGap9`
Dans cet exemple, on ajoute 9 personnes au planning. Ensuite pour chacune des personnes on peut ajouter des dates pour lesquels on est **insdiponible**.

Exemple:

`Interne1;Interne2;Interne3`
`30/11/2014;;09/03/2015`
Dans cet exemple, "Interne1" ne peut pas travailler le 30/11/2014 et Interne3 ne peut pas travailler le 09/03/2015.

Il est également possible de définir des intervalles, par exemple :

`Interne1;Interne2;Interne3`
`[30/11/2014-02/12/2014];;09/03/2015`
Dans l'exemple Interne1 sera absente du 30/11/2014 au 02/12/2014 inclus.

_Note : Ce fichier peut être édité avec Excel._