# Audit des droits des images

Dernière vérification des nouveaux visuels le 10 décembre 2026.

## État du corpus

- 144 fiches sur 150 affichent une photographie vérifiée. Le corpus comprend 139 photos sous licence ouverte et 5 sous licence limitée.
- Les quatre photos Flickr à usage non commercial et celle de la Villa Savoye publiée par l’UNESCO sont affichées sans recadrage avec leur crédit. Les fichiers Flickr sont repris dans leur version diffusée par la source.
- Les 20 nouvelles photographies et leurs licences sont référencées dans [SOURCES.md](SOURCES.md#nouvelles-r%C3%A9f%C3%A9rences-131-%C3%A0-150). Les visuels du lot précédent et leurs licences sont référencés dans [SOURCES.md](SOURCES.md#photographies-ajout%C3%A9es-au-corpus). À la Fondation Louis Vuitton, le visuel présente la vue depuis une terrasse, avec les verrières au premier plan.
- Six fiches renvoient à une galerie de photographies consultable sur le site source.

## Photographies à autoriser ou à trouver

| Référence | Motif |
| --- | --- |
| Chapelle Notre-Dame du Haut, Ronchamp | La chapelle et la Fondation Le Corbusier demandent une autorisation de reproduction. |
| Unité d’habitation de Marseille | Les œuvres architecturales et les photographies du dossier de la Fondation Le Corbusier demandent une vérification des droits avant réutilisation. |
| Bibliothèque de Muyinga | Les photographies trouvées sont créditées à leurs auteurs. La réutilisation n’est pas précisée. |
| The Arc at Green School | Les photographies d’architecture trouvées sont créditées à leurs auteurs. La réutilisation n’est pas précisée. |
| Centre d’interprétation de Mapungubwe | Une licence du photographe est signalée pour certaines vues. Les droits de reproduction de l’architecture représentée restent à confirmer. |
| Thread à Sinthian | Les photographies consultées sont créditées à Iwan Baan. La réutilisation n’est pas précisée. |

## Remplacements de mai 2026

Ces remplacements ont été choisis visuellement, importés localement et enrichis par l'audit Commons le 16 mai 2026.

- `chapel_st_ignatius` : `Seattle U St Ignatius 05`, Joe Mabel, CC BY-SA 3.0.
- `kansai_airport_terminal` : `Kansai Airport terminal 1, from the top of observation hall "sky view"`, lasta29, CC BY 2.0.
- `nelson_atkins_bloch_building` : `Bloch Building Nelson-Atkins Museum Kansas City`, Carol M. Highsmith, domaine public.
- `heydar_aliyev_center` : `HEIDAR ALIYEV CENTER WIDE ANGLE`, Avisadehh, CC0.
- `maxxi_rome` : `MAXXI Museo nazionale delle arti del XXI secolo, Roma, Italy (Unsplash)`, Alessio Lin, CC0.

Pour `ronchamp`, `unite_habitation_marseille` et `fondation_louis_vuitton`, le sujet architectural est juridiquement plus sensible, notamment parce que les sources françaises/fondations mentionnent des droits réservés ou des demandes préalables. Les remplacer par Commons doit être revérifié au cas par cas, pas seulement choisi par disponibilité visuelle. Pour `cy_twombly_gallery`, aucune image Commons directement satisfaisante n'a encore été retenue.

## Remplacements d’anciennes photos en décembre 2026

- Centre Pompidou. Vue de la Piazza depuis le Centre en 1981, par Todor Atanassov. La réutilisation libre est déclarée par Vassia Atanassova sur Commons.
- Thermes de Vals. Vue de la façade de pierre par p2cl, sous CC BY-SA 2.0.

## Sources et règles consultées

- [Wikimedia Commons - Reusing content outside Wikimedia](https://commons.wikimedia.org/wiki/Commons:Reusing_content_outside_Wikimedia)
- [Creative Commons - Reusing CC-Licensed Content](https://creativecommons.org/reusing-cc-licensed-content/)
- [UNESCO World Heritage Centre - license 19](https://whc.unesco.org/en/licenses/19/)
- [Sites Le Corbusier - legal notice](https://sites-le-corbusier.org/en/legal-notice/)
- [Le Corbusier World Heritage - legal notices](https://lecorbusier-worldheritage.org/en/legal-notices/)
- [RPBW - legal notice](https://www.rpbw.com/legal-notice)
- [Zaha Hadid Architects - terms](https://www.zaha-hadid.com/terms/)
- [Zaha Hadid Architects - image copyright notice](https://www.zaha-hadid.com/asset_packs/please-note-that-all-images-are-copyrighted-and-cannot-be-reproduced-or-published-without-zaha-hadid-architects-consent/)
- [Fondation Louis Vuitton - terms of use](https://www.fondationlouisvuitton.fr/en/terms-of-use)
- [Menil Collection - terms and conditions](https://www.menil.org/terms-and-conditions)
- [Wikimedia Commons - Seattle U St Ignatius 05](https://commons.wikimedia.org/wiki/File:Seattle_U_St_Ignatius_05.jpg)
- [Wikimedia Commons - Kansai Airport terminal 1, from sky view](https://commons.wikimedia.org/wiki/File:Kansai_Airport_terminal_1_,from_the_top_of_observation_hall_%22sky_view%22_(16041786233).jpg)
- [Wikimedia Commons - Bloch Building Nelson-Atkins Museum Kansas City](https://commons.wikimedia.org/wiki/File:Bloch_Building_Nelson-Atkins_Museum_Kansas_City.jpg)
- [Wikimedia Commons - HEIDAR ALIYEV CENTER WIDE ANGLE](https://commons.wikimedia.org/wiki/File:HEIDAR_ALIYEV_CENTER_WIDE_ANGLE.%D7%96%D7%95%D7%95%D7%99%D7%AA_%D7%A8%D7%97%D7%91%D7%94_%D7%9E%D7%A8%D7%9B%D7%96_%D7%94%D7%99%D7%99%D7%93%D7%A8_%D7%90%D7%9C%D7%99%D7%99%D7%91.jpg)
- [Wikimedia Commons - MAXXI Museo nazionale delle arti del XXI secolo, Roma, Italy](https://commons.wikimedia.org/wiki/File:MAXXI_Museo_nazionale_delle_arti_del_XXI_secolo,_Roma,_Italy_(Unsplash).jpg)

## Vérification reproductible

Commande :

```bash
npm run images:audit-rights
```

La commande contrôle les licences des photos Commons et Flickr et liste les fiches sans photographie intégrée. Elle signale les images à autoriser ou remplacer avec un code de sortie non nul.
