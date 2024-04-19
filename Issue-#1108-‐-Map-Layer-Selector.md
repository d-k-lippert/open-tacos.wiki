# Map Layers Selector [#1108](https://github.com/OpenBeta/open-tacos/issues/1108)<a id="map-layers-selector-1108"></a>

## Issue description and requirements<a id="issue-description-and-requirements"></a>

The issue #1108 included the implementation of a map layer switch selector. So far only one map layer style was implemented. So the issue was to implement 3 different map styles on this url: <https://openbeta.io/maps>. Fortunately for us one of the main contributors of the project included a clear description on how to implement and what to use, which speeded up the working process. The description also included a mockup, showing how a possible implementation could look like:

![](https://lh7-us.googleusercontent.com/9hCLeq9x-WvvKeV72xSC1BpJ_7JfrvkI5Hwrpk8_PjI-VW2Ly-Xw8wN3oEAw9XMfJ98QER3xoMxYQvowzCmB6rq92tvSqvwaea64syIoAl49rmsuzMl_63WABO42dF6ihwkA8Mlg8HE9bASVm0mStGw)

The mockup section is followed by a description of the todos that are needed to successfully implement the map layers selector:

- Develop a new LayerSwitcher component based on Radix UI[ Hover card](https://www.radix-ui.com/primitives/docs/components/hover-card)

- Add it as a child component of Map in[ GlobalMap.tsx](https://github.com/OpenBeta/open-tacos/blob/develop/src/components/maps/GlobalMap.tsx#L132)

- Position the trigger control in the lower-left corner, slightly above the map scale. Example of[ absolute position on the map](https://github.com/OpenBeta/open-tacos/blob/develop/src/components/maps/AreaInfoDrawer.tsx#L14)

The prerequisites for these todos were already met, so we did not need to install any packages as the Radix UI library was installed already and the GlobalMap.tsx also was implemented already. One requirement that was unrelated to the issue itself but to the project in general is the following. 

The project uses node.js version 18.20.2 which was the reason we had to downgrade our current version (20.22.0). We did that utilizing the nvm (Node Version Manager), which allowed us to install multiple node.js versions and switch them conveniently.

\
\
\
\
\
\
\
\
\
\


The url: <http://localhost:3000/maps> looked like this before we picked up our work:

![](https://lh7-us.googleusercontent.com/SD9G-lhcpJyCTpEdHllSdJHr8zUB0wmXxBOn9Ob2ibiOHQwLvU8ALBIkDH5tS4ZQjYBLTOJ2SsxljO7f6-o8pgwXyfaCK-fdVkksXv_CAkzZWgxWxkNjstcrG3UAuEjPUeUwElZAPgaoQwii0w5kP_M)

The task here included the changing of the static implementation of the mapstyle and passing it to the \<Map> component which is implemented as a child of the GlobalMap.tsx component. This should happen by opening an overlay menu in which 3 different map styles are available. The position for the menu should be in the bottom left above the map scale. After the implementation we figured it should look like this:

![](https://lh7-us.googleusercontent.com/MBs4hHzFFXtqQOdWGIDmi03jSPn_9HHLbiRg3KtMGhlOsND6PF9XCSq-2iDqcsT4lk_mKXHgsqWh9-tZzHFkMeLHxMp2nZzs6I4dP3FKt-aFC9Ky7Vc4xMVBIQQPDFvVNWXacj_Ji0NbNhBpmooVPto)

\
\
\
\
\
\



## Changes to the source code files:<a id="changes-to-the-source-code-files"></a>

Adjustment of the RecentContributionsMap.tsx as the nested object structure in the MAP\_STYLES changed.

![](https://lh7-us.googleusercontent.com/usao_5Dl2ajAo5ennAkDZxPvHLWEwokVrZQuCg5euxt8Efq7kx6P1zReB4VKnAIv08CUONciJ2LMZvqFv0Cza34j3oGpq66o2d72Uq8atWQowmQBes_DgNQVkMliqKcICLjiEVuA7l5jNGpHX9S0N4g)

Adding necessary changes to the GlobalMap.tsx 

![](https://lh7-us.googleusercontent.com/r8-HQ3m0EZD7NsWrwjnnoqx1kqCJkHtndgidVCRmw9jloDH9cBGnXnvCRIo6HtploUyQHGseWrnTxmt1DTTZ-hE47t_-_wm6Z-t6qxkSU3EY_OUoSNcVqnYewiZLwWoQKRxRRlinrg8V1TSkz8cb75c)

![](https://lh7-us.googleusercontent.com/cj7ylSGFJryxC1PKFB41JWpLBGRF1v7Bgn0G8JZuwIFs_HRZrSlD7Y44j6q-6Bs1idhW3LAS74VOakPy4rZQqo_R9MsQFCT8wgSb17pR4OV3HiqNHm7mmqoNM9pHXifPLoqYf3N8VJDiHfL95dKuHsQ)

\


Most of the addition were done here MapLayersSelector.tsx: 

![](https://lh7-us.googleusercontent.com/itOxNFZiSxANPULkuLY5J71swuLKbXmLjw5JC0BAuplg9U1bxYdM3GMtHs_5glpaiLNhOX7-gFJvQSauV5HD5DmKD-Sp9C5bdoDrnqbPCRvFneu8XifwW68pv0GdQmKK6HGQJSomqA6Q0q1WthSo7RE)

![](https://lh7-us.googleusercontent.com/zxE772CKUR7yIO_3n0ohJiYmemLVTHA_stkPZ1JK3TeysHTrlpXKq7csD-C15IUQFS-pTMnF-HJ5ASxH4OUP4KSJuiJ86bqh_F4LB1VfBC93q2zrWBR9KtGdxDMzDIKJbVEhazVXcqo--zOg0duR9E4)

\
\
\
\
\
\
\
\


And lastly the changes to the MapSelector.tsx:

![](https://lh7-us.googleusercontent.com/l7ekfQY9e5YqXVtQXWFeyq_P1-PBwv6IdMhF74ksUlV0Ynq65RRzPFZFX2XNOLHXSCeMU4IEGD7GC7IzgzDMZmxUsw8NVSFpqGTiNUqZqeVzJ5Oa7lpcrPHEhVbYIXsExpVoonPUray3V-ZKPuKu54c)


## The Design of the task<a id="the-design-of-the-task"></a>

Before picking up the work the group got in touch with the contributors on discord and parallel asked at the issue section on github itself whether we can pick up the work. We got assigned a short time after that to the issue on github. 

Coming up with an entrypoint for the solution for the issue above was not too hard. As one of the main contributors already suggested on what to use for the implementation and how it should look like the hardest part was coming up with the flow of data. As shown in fig. 1 we can see how the components are arranged with the GlobalMap.tsx as the parent component. 

![](https://lh7-us.googleusercontent.com/26TgYT5ZCT4XW3nb3S5NuT4VpZTuJDWDn8OEyg7nhzGBkBY5gU9rI2dNDeRfpe7LxP-qGwbvpQ60y8TAMvCg87yDXD4wRGcubqHM6jaXFUDAeDrbouCWrmqx46h_c3xul-mkrmvARC2MlZ8OUeM-7Gk)

_Fig. 1: Class UML Diagram showing the structure and dataflow of the components_

The GlobalMap component is the parent component and is implementing the Map component that actually renders the visible map. This Map component accepts a property with the name: mapStyle. To this property the map style from the enum MapSelector was passed. But this assignment was done in a static way. So in order to make the MapLayersSelector component change this style we needed to make this passing of the style dynamic. This was done by giving the mapStyle property of the Map component a reactive variable, that is updated as soon as the variable is assigned a new value. 

The next step of the implementation was to create the MapLayersSelector component. This component's purpose is to open on a hover action and to display a box containing the different available map styles. In the beginning the team implemented the Radix UI HoverCard component to see how this component would behave. This component was implemented in the MapLayersSelector component and positioned absolutely and moved to the bottom left part of the visible map. The next step was to show the different available map styles. As the MapSelector component was created previously by another contributor and contained two styles already (dataviz and outdoor), it was possible to show these mapstyles. Inside the MapSeletor component there existed a variable named MAP\_STYLES which consisted of an object which had the following properties: outdoor: ‘url/to/the/style/config’ and dataviz: ‘url/to/the/style/config’. By iterating over the keys of the MAP\_STYLES object we could show the keys in the MapLayersSelector component. The component then showed the names of the different map styles when hovered over the HoverCard. 

The next step was to implement the other requested styles. As mentioned in the issue the following styles were asked to implement:

- Minimal

- Satellite

- Outdoor

After investigating how to find the requested map style configurations the team implemented two other map styles, the satellite and the minimal (or basic) map styles. So the component then was showing 4 different styles. But so far nothing happened when the label of the style was clicked, so the team had to figure out how to let the GlobalMap component know which map style was chosen. This was done by emitting an event back to the parent component. So when a certain label is clicked a method is called, passing the key of the style. This method emits the event to the GlobalMap component and updates the mapStyle component. To do so the implementation of the MapLayersSelector component needed to listen to the emit event. By just adding emit={updateMapLayer} as a property to the MapLayersSelector and providing the update function we could make the GlobalMap component update the mapStyle which was already assigned to the Map component. So finally the map style was changed when a label inside the HoverCard was clicked. 

The last thing remaining was to not only provide the labels for the map styles but to also provide different kinds of images inside the MapLayersSelector component. To do so the team researched the [maptiler website](https://docs.maptiler.com/sdk-js/api/map-styles/#referencemapstyle) and found images for the different maptiler styles. These imageUrl were implemented in the MapSelector component by refactoring this class and adding an additional object level. These images needed to be shown in the MapLayersSelector component where also a small refactoring had to be done. The last missing part was to show in the component that is hovered which style was chosen. So the MapLayersSelector component needed central reactive variables that were showing the current imageUrl of the style and the name of the style. These variables also needed to be updated as soon as another map style was chosen. After applying all these changes and running the built in test library that is executed when trying to commit changes to the repo, the team found out that the MapSelector component was accessed by another component. And because changes were done to the object level we needed to add this level to the RecentContributionsMap too, which previously passed MAP\_STYLES.dataviz as a property to the implemented Map and now needed to pass MAPSTYLES.dataviz.style in order to work properly. 

After that a pull request was made and two different contributors left feedback to the pull request.

![](https://lh7-us.googleusercontent.com/m0bRpxzJ2JV3X_ioVxAFWcuU2GMoSiGcrM_pKUkHf1o6W7eQwYB-IFb8rwPMsc-Fvxb5_FeXcnnLjbZ37Df-th-84tfiSunYZc37Bs7LU4JrOIUWgrYKpgf5nTlMLzKPiDAsBgF0GkI11TsZIW4r7ww)

The conversation went on and possible solutions for the problem of the Radix UI Hover Card component not being triggered on mobile devices were discussed.\
![](https://lh7-us.googleusercontent.com/RxF6HRmAycdPqnjkPbLHEM965nFTT6Zg5de_z3KmZRU9hT04BqXAaFm-ONMzJ2kCuffZPDEXsQ0HOxv8mczSq_PJ1PwAJzutqdQrcaYBueCzw6l1ByTUk9jdPeUQKQVuA5tmFUwKAG4UbcwDv0EtC18)

The suggested approach of using the Pop Over component instead of the Hover Card component was followed and eventually the pull request was accepted.\
![](https://lh7-us.googleusercontent.com/E8eMEHP1JagpkVBR5oLuJ6sfql7Os6mj3mUptd_il5b2gKNoOIRJKGKjphumAdJUj4qE_oBJMaJIZY0s6z6sGiYaWeooVielQjm-sPkcrfmZ6BRHtFUP_-UXe5nyfW6a2k1DWAxeaa4_HjQVELmizLg)
