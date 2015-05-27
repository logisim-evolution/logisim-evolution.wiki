## Ajout d'une nouvelle carte
### Création de l'image

L'image est affichée dans FPGA commander doit avoir les propriétés suivantes:
* 740 x 400 pixels
* format PNG, avec fond transparent
* Le nom de l'image doit être identique à celui du fichier xml de la carte.

1. Avoir une image de la carte
2. Ouvrir avec gimp
3. Ajuster la taille de l'image pour qu'elle soit égale ou inférieure à 740x400 pixels
4. Créer une image vide avec gimp
5. Coller l'image de la carte
6. Enregistrer au format png (garder aussi l'image gimp (.xcf)
7. Créer un dossier dans boards_model et y mettre ces deux fichiers.

[[gimp_config.png]]

### Utilisation de Board Editor

Dans logisim, dans FPGA_menu, cliquer sur "BoardEditor", puis, cliquer au milieu de l'interface (où il y a du texte), puis choisir l'image png.

L'opération suivante consiste à ajouter les différents éléments sur l'image avec un "click & drag" à l'endroit où se trouve l'élément.

Après 2 essais, on remarque que c'est vraiment pas pratique et que le plus simple est de modifier un fichier xml d'une carte déjà existante. Mais, le problème est que le fichier xml contient aussi l'image png sous forme de text.

Il faut donc quand même créer le fichier xml avec BoardEditor. Pour dégriser le bouton "done and save" il faut au minimum remplir les champs de la fpga et un I/O. 

* Faire un click&drag sur l'image, cliquer sur "Define the FPGA parameters", remplir les champs (avec les infos de la fpga ou des valeurs quelquonques)
* Cliquer sur "done and store"
* Faire un click&drag sur l'image, cliquer sur "Define a Button" , remplir le champ
* Cliquer sur "done and store"
* Cliquer sur "done and save" puis sauver le fichier xml. (n'importe où tant que c'est logique)
* Passer ensuite à l'étape modification du fichier xml

[[boardEditor_fpga_parqam.png]]

### Modification du fichier xml

Le fichier xml décrit plusieurs éléments:

* Les informations sur la FPGA.
* La position sur l'image des différents éléments (IO, led, switch, 7seg...) ainsi que leur pin correspondante sur la FPGA.
* L'image est enregistrée à la fin du fichier xml.

**Informations sur la FPGA**

Les informations sur la fpga sont inscrites dans la section BoardInformation du fichier xml.

    <BoardInformation>
    <!--This section decribes the FPGA and its clock-->
    <ClockInformation FPGApin="PIN_H5" Frequency="1000000" IOStandard="Default" PullBehavior="Float"/>
    <FPGAInformation Family="MAX V" JTAGPos="1" Package="FBGA 256" Part="5M570ZF256C5" Speedgrade="5" USBTMC="false" Vendor="ALTERA"/>
    <UnusedPins PullBehavior="Float"/>
    </BoardInformation>

Si les informations sur la FPGA introduites dans BoardEditor sont correctes, passer directement au point IO de la carte .

La méthode la plus simple est de prendre un fichier xml existant avec la même fpga (ou de la même famille). Et modifier le composant, la fréquence et la pin correspondant au clock. Si il n'y a pas de carte utilisant déjà le composant dans logisim, il faut prendre les informations dans le datasheet et sur le schéma de la carte (pin du clock, package).

La gestion du clock est une spécialité de logisim. Dans fpga commander, il faut choisir la fréquence du circuit. Dans la génération du vhdl, le clock sera ajusté pour correspondre à la fréquence choisie (en fonction de la fréquence du champ Frequency). La fréquence est limitée à quelques KHz.

Dans le cas où il y a plusieurs clocks sur la carte (par exemple la MaxV), le clock standard sera assiné la la pin du clock de logisim et l'autre (clock à fréquence variable dans notre cas) sera assigné à une pin IO standard.

-Clock Main: 1MHz sur pin H5 (clock par défaut dans logisim)
-Clock Gen: variable en 13.33MHz et 160MHz  sur pin J5 (pour l'utiliser dans logisim, utiliser cette pin et pas le clock logisim)

**IO de la carte**

Les IO's se trouvent dans la section IOComponents du fichier xml.

Les io's sont définies par

* le type (led, boutton, ...)
* la pin FPGA correspondante
* la position sur l'image
* options en fonction du type

Ci-dessous, la liste des types de composants déjà utilisés.

* Button
* LED
* SevenSegment
* RGBLED
* PortIO
* Pin (entrée/sortie)
* DIPSwitch

Exemple de déclaration d'un composant

Les deux lignes ci-dessous sont la déclaration d'une led et d'un bouton.

    <Button ActivityLevel="Active low" FPGAPinIOStandard="Default" FPGAPinName="PIN_D2" FPGAPinPullBehavior="Float" Height="23" LocationX="56" LocationY="157" Width="23"/>
    <LED ActivityLevel="Active low" FPGAPinDriveStrength="Default" FPGAPinIOStandard="Default" FPGAPinName="PIN_F3" Height="9" LocationX="105" LocationY="275" Width="9"/>

Dans ces lignes, le type correspond au premier mot, ActivityLevel désigne la polarité, FPGAPinName désigne la pon correspondant à la FPGA. Les 4 derniers champs correspondent à la position du composant sur l'image.

Les ports se décrivent comme un composant standard, il faut juste indiquer à quel pin de la FPGA correspondent les pins du connecteur. Mais, il y a des cas spéciaux, par exemple dans le connecteur 80P des cartes du reds, les pins 1 et 80 sont des pins d'alimentation et il n'est pas possible de l'assigner. Il sera donc décrit comme un port de 78 pins, la pin 2(sur 80) du connecteur est décrite comme:  FPGAPin_0="PIN_A4"

Il n'est pas possible d'avoir de pin d'alimentation au milieu du connecteur.

    <PortIO ActivityLevel="Active low" FPGAPinIOStandard="Default"  FPGAPin_0="PIN_A4" FPGAPin_1="PIN_B4"
    FPGAPin_2="PIN_A5" FPGAPin_3="PIN_B5" FPGAPin_4="PIN_A6" FPGAPin_5="PIN_B6" FPGAPin_6="PIN_C7"
    FPGAPin_7="PIN_A8" FPGAPin_8="PIN_A9" FPGAPin_9="PIN_B9" FPGAPin_10="PIN_B10" FPGAPin_11="PIN_C10"
    FPGAPin_12="PIN_C11" FPGAPin_13="PIN_D11" FPGAPin_14="PIN_C12" FPGAPin_15="PIN_D12" FPGAPin_16="PIN_C13"
    FPGAPin_17="PIN_B14" FPGAPin_18="PIN_C15" FPGAPin_19="PIN_B16" FPGAPin_20="PIN_D14" FPGAPin_21="PIN_D13"
    FPGAPin_22="PIN_E14" FPGAPin_23="PIN_E13" FPGAPin_24="PIN_F14" FPGAPin_25="PIN_F13" FPGAPin_26="PIN_G14"
    FPGAPin_27="PIN_H16" FPGAPin_28="PIN_H12" FPGAPin_29="PIN_J16" FPGAPin_30="PIN_J12" FPGAPin_31="PIN_K16"
    FPGAPin_32="PIN_L16" FPGAPin_33="PIN_L15" FPGAPin_34="PIN_M16" FPGAPin_35="PIN_M15" FPGAPin_36="PIN_N16"
    FPGAPin_37="PIN_N15" FPGAPin_38="PIN_N13" FPGAPin_39="PIN_A2" FPGAPin_40="PIN_B3" FPGAPin_41="PIN_C4"
    FPGAPin_42="PIN_D4" FPGAPin_43="PIN_C5" FPGAPin_44="PIN_D5" FPGAPin_45="PIN_C6" FPGAPin_46="PIN_A7"
    FPGAPin_47="PIN_B8" FPGAPin_48="PIN_C8" FPGAPin_49="PIN_C9" FPGAPin_50="PIN_A10" FPGAPin_51="PIN_A11"
    FPGAPin_52="PIN_B11" FPGAPin_53="PIN_A12" FPGAPin_54="PIN_B12" FPGAPin_55="PIN_A13" FPGAPin_56="PIN_B13"
    FPGAPin_57="PIN_C14" FPGAPin_58="PIN_A15" FPGAPin_59="PIN_D16" FPGAPin_60="PIN_D15" FPGAPin_61="PIN_E16"
    FPGAPin_62="PIN_E15" FPGAPin_63="PIN_F16" FPGAPin_64="PIN_F15" FPGAPin_65="PIN_G16" FPGAPin_66="PIN_G15"
    FPGAPin_67="PIN_H15" FPGAPin_68="PIN_H14" FPGAPin_69="PIN_J15" FPGAPin_70="PIN_J14" FPGAPin_71="PIN_K15"
    FPGAPin_72="PIN_K14" FPGAPin_73="PIN_L14" FPGAPin_74="PIN_L13" FPGAPin_75="PIN_M14" FPGAPin_76="PIN_M13"
    FPGAPin_77="PIN_N14" Height="44" LocationX="244" LocationY="22" NrOfPins="78" Width="216"/>

**Compilation**

Une fois que le fichier xml est terminé, il faut le copier dans dans le répertoire suivant:  logisim/resources/logisim/boards. C'est le répertoire qui sera ajouté à logisim lors de la compilation.

La compilation de logisim ne vérifie pas si le fichier xml comporte des erreurs. Si il comporte des erreurs c'est dans FPGA commander, lorsqu'on va le voir (la carte n'est pas sélectionnable ou alors il y a message d'erreur lorsqu'on clique sur download.