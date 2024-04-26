# Issue [#1066](https://github.com/OpenBeta/open-tacos/issues/1066)<a id="issue-1066"></a>

## Issue description and requirements<a id="issue-description-and-requirements"></a>

The issue #1066 revolved around code redundancy. There was a portion of code that was repeated in multiple places throughout the React application, leading to maintenance headaches and potential bugs due to inconsistencies. To address this, we took the initiative to refactor the repetitive code into a reusable component.

The mentioned portion of the code was in charge of rendering the "Climb", "Crag" and "Area"; all of which present a similar layout: a two columns grid, that changes on mobile to stacked sections. The content of each column changes depending on the page.

Example for Area page (desktop)
<img width="1463" alt="Screenshot 2024-04-26 at 10 27 45" src="https://github.com/d-k-lippert/open-tacos/assets/67206170/958f86ec-0b87-4ae8-9b22-c3875b596eff">

Example for Area page (mobile)
<img width="531" alt="Screenshot 2024-04-26 at 10 28 18" src="https://github.com/d-k-lippert/open-tacos/assets/67206170/659d7a10-8d92-40d2-bab7-2911fe924776">

The issue describes the TODOs that are required to successfully resolve the it:

- Improve `AreaPageContainer` to support a left and right child component
  - `AreaPageContainer` is the component that handles rendering the Area page. The idea of this task is that this component should receive the new generic component that renders the two-column layout

- Replace the divs in climb and area pages with the new component
  - This is replacing the old implementation with our new component.


## Changes to the source code files:<a id="changes-to-the-source-code-files"></a>

The common pattern that we want to replace had this general structure:

```
<div className='area-climb-page-summary'>
  <div className='area-climb-page-summary-left'>
    ... some content ...
  <div className='area-climb-page-summary-right'>
    ... some content ...
  </div>
  </div>
</div>
```

This would be repeated for every specific case with different CSS classes with similar implementations. To encapsulate this into a component, we created the `Summary` component:

```
interface Props {
  columns: {
    left: ReactNode
    right?: ReactNode
  }
}

export const Summary: React.FC<Props> = ({ columns: { left, right } }) => (
  <div className='area-summary'>
    <div className='area-summary-left'>{left}</div>
    {right != null ? <div className='area-summary-right'>{right}</div> : null}
  </div>
)
```

This component receives `left` and `right` React nodes, which would handle each page's different content, with the `right` node being optional. We also implemented new CSS classes with generic names, that don't reference any specific page.

To adapt the `AreaPageContainer` to receive this component, we simply added a new React node `prop` to it: `summary`, and conditionally render it on the corresponding position.

<img width="691" alt="Screenshot 2024-04-26 at 10 51 15" src="https://github.com/d-k-lippert/open-tacos/assets/67206170/b7f0039a-bdb6-4b14-8b03-24face93d913">


Finally, we went to every implementation of this pattern and replaced it with our new component. This was the task that took the longest since we had to encapsulate the content of each column into its own local component to then pass it to the `Summary` component, while also continuously testing to ensure the refactor didn't affect the resulting visuals

## The Design of the task<a id="the-design-of-the-task"></a>

Before picking up the work the group got in touch with the contributors on discord and parallel asked at the issue section on github itself whether we can pick up the work. We got assigned a short time after that to the issue on github. 

Coming up with an entrypoint for the solution for the issue above was not too hard. As one of the main contributors already suggested on what to use for the implementation and how it should look like the hardest part was coming up with the flow of data. As shown in fig. 1 we can see how the components are arranged with the GlobalMap.tsx as the parent component. 

![](https://lh7-us.googleusercontent.com/26TgYT5ZCT4XW3nb3S5NuT4VpZTuJDWDn8OEyg7nhzGBkBY5gU9rI2dNDeRfpe7LxP-qGwbvpQ60y8TAMvCg87yDXD4wRGcubqHM6jaXFUDAeDrbouCWrmqx46h_c3xul-mkrmvARC2MlZ8OUeM-7Gk)

_Fig. 1: Class UML Diagram showing the structure and dataflow of the components_

The GlobalMap component is the parent component and is implementing the Map component that actually renders the visible map. This Map component accepts a property with the name: mapStyle. To this property the map style from the enum MapSelector was passed. But this assignment was done in a static way. So in order to make the MapLayersSelector component change this style we needed to make this passing of the style dynamic. This was done by giving the mapStyle property of the Map component a reactive variable, that is updated as soon as the variable is assigned a new value. 


