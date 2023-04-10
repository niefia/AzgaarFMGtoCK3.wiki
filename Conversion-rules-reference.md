This page is a reference to how elements in Azgar are translated into Ck3 when converting. Because we are still in early development, this page might not always be up to date. Please let us know if you spot any mistakes or you feel it lacks information.

# Geography
* Provinces that have no burgs will become wastelands. 
![image](https://user-images.githubusercontent.com/16963894/225850925-f376fd65-83bb-416d-ae95-fac21f013a6c.png)
* Provinces become counties and duchies belonging de jure to the state they are part of.
* States become both Kingdoms and Empires currently. States with a suzerain will become kingdoms in the empire of the suzerain
* Burgs not assigned to any state will cause bugs and should be avoided.
* Everyone's title is feudal, the government type has no influence on the conversion (yet).

# Religion
* Folk religions will become unreformed, Organized, Heresy and Cults type religions will be organized
* Religion heritage is respected for up to level 2 of religions.
![rellevel2](https://user-images.githubusercontent.com/99533148/225960816-89d35397-ecdd-46fb-9cd5-d287abf8780d.png)

* Religion families are generated based on the level 1 religions.
![relfamily](https://user-images.githubusercontent.com/99533148/225961318-409a289a-5ff8-4344-8596-a76cb14ff709.png)


* Tenets are assigned at random.
* Icons are assigned at random.



# Provinces
Provinces from Azgaar convert directly into Counties in CK3


# Baronies
Barony generation follows a system similar to this https://www.redblobgames.com/pathfinding/distance-to-any/#region-growth
where each town's cell is used as a seed point to begin barony generation from, and the barony will expand to any cell within the same province that distance is closest to that burg connected by land. This has the advantage of also allowing the names of burgs to become the Barony names in CK3. This also means however that small islands or island clusters will never be part of the same barony since the generation won't pathfind across ocean.

The reason cells aren't used directly for Baronies is that this produces too many baronies per province. If we did that then this would be the result: 
![image](https://user-images.githubusercontent.com/99533148/225958827-4c3eff3d-f286-496b-9d71-92578ffa4587.png)
