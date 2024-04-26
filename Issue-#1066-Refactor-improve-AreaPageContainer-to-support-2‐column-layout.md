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

Example of integration:

<img width="1229" alt="Screenshot 2024-04-26 at 11 00 27" src="https://github.com/d-k-lippert/open-tacos/assets/67206170/3ea88f5d-e13d-4456-aab0-e40de216d7d7">


## The Design of the task<a id="the-design-of-the-task"></a>

In order to select the task, we searched through the different open issues on the github repository. When we found an interesting one, we reached out to the owners, who then assigned the issue to us.

<img width="859" alt="Screenshot 2024-04-26 at 11 03 39" src="https://github.com/d-k-lippert/open-tacos/assets/67206170/22c1d3b9-96a7-4737-ae11-9a4df29210c9">

The change was very simple (although laborious), so coming up with a solution was not a difficult task. However, understanding how to reach each page in order to properly test took some time, since we were not totally familiar with the application. Below we leave the basic diagram of the new React Component we created:

![Diagrama sin título drawio](https://github.com/d-k-lippert/open-tacos/assets/67206170/144a3a34-aad5-4501-b00e-bb1d231861d6)

We then pulled the repository and run the project. This was also very simple since they have everything containerized, and it automatically connects to a dev backend. 

Once we implemented the component, integrated it and manually tested, we submitted [the PR](https://github.com/OpenBeta/open-tacos/pull/1119). This had a specific format we had to follow, where we would document the type of PR, the issue it addresses, add a description and some notes in case there was any.

<img width="1065" alt="Screenshot 2024-04-26 at 11 21 43" src="https://github.com/d-k-lippert/open-tacos/assets/67206170/465c2f86-91a0-4422-8126-3faf43a3b34f">

After a couple of days, we got feedback asking us to make a simple change. Once we did it, the PR was approved and merged
<img width="967" alt="Screenshot 2024-04-26 at 11 23 26" src="https://github.com/d-k-lippert/open-tacos/assets/67206170/a7f3849d-7dd0-47c9-8177-3bc98284f5f0">

As an additional note, we were added as contributors to the site after merging the PRs:

<img width="578" alt="Screenshot 2024-04-26 at 11 24 15" src="https://github.com/d-k-lippert/open-tacos/assets/67206170/258eb07e-a42f-41c7-b739-364adfa79c54">



