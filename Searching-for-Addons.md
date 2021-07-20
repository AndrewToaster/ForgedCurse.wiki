To search for addons you need to use the `ForgeClient.Addons.SearchAddons` method. This method accepts one parameter, an `AddonQueryBuiler` class.
This class is used for creating a search query using the Builder style.

Basic example how to get the first 10 featured mods
```csharp
// Required usings
using System;
using ForgedCurse;
using ForgedCurse.Enumeration;
using ForgedCurse.Json;
using ForgedCurse.Utility;
using ForgedCurse.Utility.Helper;

// The actual method
public async Task GetFeaturedMods()
{
    ForgeClient client = new ForgeClient();

    Addon[] mods = await client.Addons.SearchAddons(new AddonQueryBuilder()
        .WithGame(ForgeGames.Minecraft) // can also be 432
        .WithSection(MinecraftSection.Mod)
        .WithAmount(10)
        .WithSorting(AddonSorting.Featured)).ConfigureAwait(false);

    // Do something with the mods
    foreach (Addon mod in mods)
    {
        Console.WriteLine(mod.Name);
    }    
}
```