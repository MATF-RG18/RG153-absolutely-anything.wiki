#### Za ovaj commit:
Implementirane sve boje za sve objekte. Implementirana prava logika switch-a. Implementirana preko trigger promenljivih za svaki atribut svakog objekta, originalni plan je bio ovaj koncept generalizovati. Ali sumnjam da ce biti implementiran do kraja prosto zbog vremena. Veoma bitna stvar, boje su implementirane odvojeno od svih ostalih atributa, odnosno boja moze da utice samo na skupine objekata koje su vec prisutne, ali ne i na one koje vec nisu prisutni. Implementirana animacija za ulazak i izlazak iz nivoa. Implementiran drugi nivo, napravljene funkcije za generisanje potrebnih objekata 
![nivo1](https://i.imgur.com/JCUcSlg.png)
![nivo2](https://i.imgur.com/ADdRpwD.png)

#### Za sledeci commit:
Potrebno implementirati logiku u drugi nivo i uslove za pobedu u oba nivao. Kao i implementirati posebne animacije svaki put kada se interaguje sa objektom u prvom i drugom nivou.