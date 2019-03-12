## 23.-28.02.2019
* listRecipes: pridany vypis receptov z db podla userID
* addRecipe: moznost pridat recept dvomi sposobmi*:
 1. cez id receptu (resp. sa v db do tabulky recipeAccess prida zaznam o tom, ze dany user ma k dispozicii zadany recept)
 2.  vytvorenim noveho receptu - zadava sa nazov, vyberu sa ingrediencie z exitujuceho zoznamu** a k nim sa zvoli mnozstvo a jednotka (zatial su jedine mozne jednotky ml, dcl, l, g, dkg, kg, pcs, tsp, tbsp, cup***)
* sidebar: vypisuje iba inventare, ktore ma k dispozicii dany user
* addInventory: moznost vytvorit novy inventar - zada sa nazov a notes k inventaru

## 29.02.2019-02.03.2019
* dokoncenie zvysnych crudov (editInventory, detailInventory, addIngredient - bez react-native-camera, drobne upravy ostatnych crudov)

## NOTES
* akordion komponent z NativeBase nefunguje, pravila som si vlastny
* ** zatial vyberane ingrediencie musia uz existovat (aj ked ich mnozstvo v inventaroch je 0), casom by som rada pridala moznost zadat ingredienciu, ktora este v zozname ingrediencii nie je
* *** pcs, tsp, tbsp, cup - aplikacia bude aj v slovencine aj v anglictine, pri vyvoji budem pouzivat anglicke verzie
* pridavanie obrazkov zatial nie je naimplementovane, avsak obrazky sa budu dat pridat aj v addRecipe aj addInventory (a budu sa dat zmenit v editRecipe/editInventory) ingrediencie budu mat tiez svoje obrazky
* addRecipe vyzera skaredo, viem, upravim v marci