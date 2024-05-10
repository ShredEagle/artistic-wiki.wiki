# Modèle

* Le pivot de tous les modèles est a l'origine du modèles (0, 0, 0)

* La modélisation des Assets 3D doivent se baser sur la proportion suivante : 1m = 1 "tile" dans le game

* Les modèles peuvent contenir plusieurs matériels

* Tous les modèles exportés doivent être "joined" avant l'export (un plugin blender sera créé pour aider)

# Matériaux
:warning: **Les matériaux sont définis dans blender, donc ils doivent être nommé proprement dans blender** :warning: 

* Un matériel contient 3 maps:
  * Un map metallic/roughness
    * rouge -> metallic
    * vert -> roughness
  * Un normal map
  * Un albedo map (RGBA)

* Toutes les maps doivent être 2048x2048 pixel

## UV unwrapping
* Vertical and Horizontal UV edge vertices should be snap to a pixel corner

# Fichiers
## Textures
`t_type_nomdelatexture.png`

type possible:
* alb -> albedo
* mrao -> metallic/roughness + ambient occlusion
* n -> normal map
* h -> height map 

## Modèles
`m_nomdumodele.blend`
