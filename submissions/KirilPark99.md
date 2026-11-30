# Team Project Interview — «Книжная полка»

- **Candidate:** Kirill (`KirilPark99`) — backend
- **Teammate and interviewer:** Yuri (`Yurechik22`) — frontend

«Книжная полка» is a bookstore demo where users can browse, search, and sort books, add them to a cart, and see the updated total.

## My contribution

- Built the catalog API and the cart total endpoint. The server calculates totals using prices from the catalog.
- Added input validation and unit tests for cart calculations and invalid items.
- Aligned book IDs across the frontend and backend while keeping previously saved carts compatible.
- Configured Express to serve both the frontend and the API on Render.

In the interview, I demonstrate the store and its API, show our Jira board, and add two backend unit tests during live coding. The final test run in the recording shows 17 passing tests.

## Links

- [Live demo](https://shop-rs-school.onrender.com/)
- [Team repository](https://github.com/KirilPark99/shop-rs-school)
- [Jira board](https://kirilparkhanov.atlassian.net/jira/software/projects/SHOP/boards/3?filter=&groupBy=none&atlOrigin=eyJpIjoiNmEzOWFjMDZiMzFlNGExNTkwMTI2YWM1N2ViYmFhNWEiLCJwIjoiaiJ9) — also shown in the recording at 03:05
- [My backend interview as the candidate](https://drive.google.com/file/d/1n_7G4t2KpcsE6WqPJoXeYG877-GFQ3KM/view?usp=sharing)
- [Backend implementation PR #6](https://github.com/KirilPark99/shop-rs-school/pull/6)
