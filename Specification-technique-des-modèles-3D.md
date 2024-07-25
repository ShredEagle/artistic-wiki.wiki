# Modèle

* Le pivot de tous les modèles est a l'origine du modèles (0, 0, 0)

* La modélisation des Assets 3D doivent se baser sur la proportion suivante : 1m = 1 "tile" dans le game

* Les modèles peuvent contenir plusieurs matériels

* Tous les modèles exportés doivent être "joined" avant l'export (un plugin blender sera créé pour aider)

# Matériaux
:warning: **Les matériaux sont définis dans blender, donc ils doivent être nommé proprement dans blender** :warning: 

* Un matériel contient 3 maps:
  * Un map courbure/height map:
    * channel red: courbure
    * channel blue: height
  * Un map metallic/roughness/ao
    * channel red: metallic
    * channel blue: ao
    * channel green: roughness
  * Un normal map
  * Un albedo map (RGBA)

* Toutes les maps doivent être 2048x2048 pixel

## UV unwrapping
* Vertical and Horizontal UV edge vertices should be snap to a pixel corner
* Texture d'alignement des mipmaps (bleu = 1024px, jaune = 512px, violet = 256px, vert = 128px). Pour aligner se placer sur le bord gauche ou haut d'une ligne
![texture_pixel_aligment](https://github.com/ShredEagle/artistic-wiki/assets/971751/37287086-b93a-4926-9e8c-7d214c819327)


# Fichiers
## Textures
`t_nomdelatexture_type.png`

type possible:
* alb -> albedo
* mrao -> metallic/roughness + ambient occlusion
* n -> normal map
* h -> height map
* mask -> all the masks

## Modèles
`m_nomdumodele.blend`
