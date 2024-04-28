# Issue [#1113](https://github.com/OpenBeta/open-tacos/issues/1113)<a id="issue-1113"></a>

## Issue description and requirements<a id="issue-description-and-requirements"></a>

The issue #1113 was actually a feature request. It was requested to synchronise the coordinates and zoom level in the URL to be able to share the complete url to the map and see the same zoom and coordinates. 

The issue contained an example of such a behaviour on the differen website, with an example of what the url might look like and the place on the project where this functionality should be added.

TODO: Picture of the issue


## Changes to the source code files:<a id="changes-to-the-source-code-files"></a>

It was a pretty standar task to implement. Syncing the state of the website with the url is not that hard.
To imlpement this particular request I found the component that holds map functionality.

This component was used in two different places
TODO: picture of the Usage

Therefore, it was important to maintain backward compatibilities.

Eventually I added one additional property for controlling the state of the map
```
initialZoom
```

And a callback that will communicate current zoom and coordinated when user move the map

```
onCameraMovement
```

TODO: Picture of the GlobalMap.tsx changes

On the consumer-component I receive changes from the main component and sync them with the data in the URL 

TODO: Picture of FullscreenMap.tsx


## The Design of the task<a id="the-design-of-the-task"></a>

In order to select the task, we searched through the different open issues on the github repository. When we found an interesting one yeat suitable for the first issue, we reached out to the owners, who then assigned the issue to us.

<img width="859" alt="Screenshot 2024-04-26 at 11 03 39" src="https://github.com/d-k-lippert/open-tacos/assets/67206170/22c1d3b9-96a7-4737-ae11-9a4df29210c9">

It was really very convinient to contribute to this project, since they are using the industry leading framework Next.js. They also set up static analysis rule which helps to follow their guidlines.

Once I implemented the requested changes I create [a PR](https://github.com/OpenBeta/open-tacos/pull/1125).
The very same day I got a few comments on my changes, which were very helpful. Appart from the comments it was really nice to get a possitive feedback

TODO: picture of a hear reaction

Each pull request also has a specific template which is also helpful for contributors.

This is the short demostration of the changes

TODO: gif



