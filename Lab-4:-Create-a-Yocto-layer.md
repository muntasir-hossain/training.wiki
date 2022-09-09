<u>Objectives</u>

* Create a new Yocto layer
* Interface this custom layer to the existing Yocto project
* Use applications from custom layers

<u>Create and integrate a new layer</u>
```
➜ source poky/oe-init-build-env
➜ bitbake-layers create-layer -p 7 ../meta-bootlinlabs
# Add the path of the newly created layer to the BBLAYERS variable (located in $BUILDDIR/conf/bblayers.conf)
# Validate the integration of the meta-bootlinlabs layer
➜ bitbake-layers show-layers
```
<u>Add a recipe to the layer</u>
```
➜ mkdir -p ../meta-bootlinlabs/recipes-games/
➜ mv ../poky/meta/recipes-extended/ninvaders ../meta-bootlinlabs/recipes-games/
# check if the replacement was successful
➜ bitbake-layers show-recipes ninvaders
```