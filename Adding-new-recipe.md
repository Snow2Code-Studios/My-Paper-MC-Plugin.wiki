To add a new recipe, follow these instructions:

1. Create a .java file in [text]org.snow2code.plugin.recipes(url)https://github.com/Snow2Code-Studios/My-Paper-MC-Plugin/tree/main/src/main/java/org/snow2code/plugin/Recipes

2. Copy and paste the code:
```JAVA
package org.snow2code.plugin.recipes;

import org.bukkit.Material;
import org.bukkit.NamespacedKey;
import org.bukkit.inventory.ItemStack;
import org.bukkit.inventory.ShapedRecipe;
import org.bukkit.inventory.ShapelessRecipe;
import org.bukkit.inventory.meta.ItemMeta;
import org.snow2code.util.interfaces.CustomRecipe;

public class RecipeNameHere implements CustomRecipe {

    /*
     * 
     * Change if you want the recipe to be enabled.
     * true: Enabled
     * false: Disabled
     * 
    */
    public boolean enabled = true;

    private static final String ITEM_NAME = "Item Name Here";

    @Override
    public void register()
    {
        // Change everything as needed, like Material.SNOW

        ItemStack item = new ItemStack(Material.SNOW);
        ItemMeta meta = item.getItemMeta();


        // The custom recipe, change it as needed
        ShapelessRecipe recipe = new ShapelessRecipe(getKey(), item);
        recipe.addIngredient(4, Material.SNOWBALL);

        plugin.getServer().addRecipe(recipe);
    }

    @Override
    public NamespacedKey getKey() {
        return new NamespacedKey(plugin, "the_item_key");
    }

    @Override
    public boolean isEnabled() {
        return enabled;
    }
}
```

3. Edit code as needed

And done. Remember to have the enabled variable set to true if you want it to register