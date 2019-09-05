## Frontend Routes
Our components are organized as follows:
* `Root`
   - `App`
      - `NavBarTop`
      - `NavBarSide`
      - (main component goes here)
The following routes, defined in App, will render components between `NavBarTop` and `NavBarSide`.
* `/`
   - VideoIndex
* `/login`
   - SessionForm
* `/signup`
   - SessionForm
* `/video/:videoId`
   - VideoComponent
   - CommentIndex
   - CommentForm
   - LikeComponent
   - DislikeComponent
* `/upload`
   - VideoForm
* `/edit`
   - VideoForm