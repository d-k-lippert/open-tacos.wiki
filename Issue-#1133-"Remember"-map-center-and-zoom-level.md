# Issue [#1113](https://github.com/OpenBeta/open-tacos/issues/1113)<a id="issue-1113"></a>

## Issue description and requirements<a id="issue-description-and-requirements"></a>

The issue #1113 was actually a feature request. It was requested to synchronise the coordinates and zoom level in the URL to be able to share the complete url to the map and see the same zoom and coordinates. 

The issue contained an example of such a behaviour on the differen website, with an example of what the url might look like and the place on the project where this functionality should be added.

<img width="855" alt="Screenshot 2024-04-28 at 18 46 01" src="https://github.com/d-k-lippert/open-tacos/assets/38503175/ffa2fa9d-b3f4-43fe-bbf5-6662f973abe2">


## Changes to the source code files:<a id="changes-to-the-source-code-files"></a>

It was a pretty standar task to implement. Syncing the state of the website with the url is not that hard.
To imlpement this particular request I found the component that holds map functionality.

This component was used in two different places

<img width="450" alt="Screenshot 2024-04-28 at 18 50 27" src="https://github.com/d-k-lippert/open-tacos/assets/38503175/5635112f-699f-4f4b-abce-7ae3efdaad76">

Therefore, it was important to maintain backward compatibilities.

Eventually I added one additional property for controlling the state of the map
```
initialZoom
```

And a callback that will communicate current zoom and coordinated when user move the map

```
onCameraMovement
```

<img width="1981" alt="Screenshot 2024-04-28 at 18 53 04" src="https://github.com/d-k-lippert/open-tacos/assets/38503175/93c5b86e-274e-4d8e-83e0-dfc69fc4355f">

On the consumer-component I receive changes from the main component and sync them with the data in the URL 

<img width="1117" alt="Screenshot 2024-04-28 at 18 55 15" src="https://github.com/d-k-lippert/open-tacos/assets/38503175/d1ae3984-1b65-4f7d-b96b-fb17693eaa48">

## The Design of the task<a id="the-design-of-the-task"></a>

In order to select the task, I've searched through the different open issues on the github repository. When I found an interesting one yeat suitable for the first issue, there was already created pull request. But it didn't seem to be ready and appeared to be abandoned. So I took over the task and implemented the requested changes. That was appreciated by the community.

It was very convenient to contribute to this project, since they are using the industry leading framework [Next.js](https://nextjs.org). They also set up static analysis rules which helps to follow their guidelines.

Once I implemented the requested changes I created [a PR](https://github.com/OpenBeta/open-tacos/pull/1125).
The very same day I got a few comments on my changes, which were very valuable. Apart from the comments it was really nice to get a positive feedback.

<img width="352" alt="Screenshot 2024-04-28 at 19 02 58" src="https://github.com/d-k-lippert/open-tacos/assets/38503175/42343486-2e2f-4731-ada4-475ddc59f171">

Each pull request also has a specific template which is also helpful for contributors.

This is the short demostration of the changes

![save-map](https://github.com/d-k-lippert/open-tacos/assets/38503175/d029b9fd-04a8-47df-8689-0035d61aa82a)




