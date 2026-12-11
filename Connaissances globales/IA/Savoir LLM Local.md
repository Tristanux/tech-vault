Guides
Basique : https://www.youtube.com/watch?v=UngVdAsQEiU
Full : https://github.com/msb-msb/awesome-local-ai
Gros modèle MoE avec perfs : 
- https://www.youtube.com/watch?v=8F_5pdcD3HY
- https://www.youtube.com/watch?v=0AqpaFm11oI


**Ne pas changer de modèle sans raison**
- perte du contexte, il faut le réinjecter et donc consommer des ressources
- coûts inattendus si le modèle est plus cher (si pas local)

**Être précis tout en limitant le contexte, équilibre constant à garder**
- Les LLMs ne sauvegardent pas le contexte, ils le prépendent à chaque nouvelle requête, donc plus le contexte s'enrichit, plus les requêtes sont chères en tokens, complexes donc sujettes à des hallucinations etc.
- Mais le contexte est indispensable, pour ne pas se répéter tout le temps et être obligé de réinjecter des précisions à chaque prompt
- On cherche un équilibre : un contexte concis, précis, sans conflits internes, bien hiérarchisé. Maximum d'info utiles et non redondantes pour le modèle sans le surcharger pour autant.

## Guidelines contexte selon les usages

8K : conversations basiques 
32K: conversations, petite codebase et quelques pages de doc
64K: codebase moyenne, recherche dans dizaines de pages de doc
128K: grosses codebases, documentations complètes, bouquins entiers

Attention, les agents augmentent considérablement la consommation de tokens, ils tiennent une mémoire contextuelle qui les rend plus efficaces, mais aussi plus lourds.