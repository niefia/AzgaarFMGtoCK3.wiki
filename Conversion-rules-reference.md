This page is a reference to how elements in Azgar are translated into Ck3 when converting. Because we are still in early development, this page might not always be up to date. Please let us know if you spot any mistakes or you feel it lacks information.

# Geography
* Provinces that have no burgs will become wastelands. 
![image](https://user-images.githubusercontent.com/16963894/225850925-f376fd65-83bb-416d-ae95-fac21f013a6c.png)
* Provinces become duchies belonging de jure to the state they are part of.
* Burgs not assigned to any state will cause bugs and should be avoided.
* De Jure Empires are formed for the Kingdom tier titles, meaning that there are no multi-kingdom empire titles.
* Everyone's title is feudal, the government type has no influence on the conversion (yet).

# Religion
* Folk religions will become unreformed, Organized, Heresy and Cults type religions will be organized
* Religion heritage is respected.
* Tenets are assigned at random.

# Provinces
Provinces from Azgaar convert directly into Counties in CK3


# Baronies
Barony generation follows a system similar to this https://www.redblobgames.com/pathfinding/distance-to-any/#region-growth
where each town's cell is used as a seed point to begin barony generation from, and the barony will expand to any cell within the same province that's distance is closest to that towns. This has the advantage of also allowing the names of towns to become the Barony names in CK3

The reason cells aren't used directly for Baronies is that this produces too many baronies per province. See here: 
![image](https://user-images.githubusercontent.com/99533148/225958827-4c3eff3d-f286-496b-9d71-92578ffa4587.png)
