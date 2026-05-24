We need to design a system to automatically post image and text ads on facebook using their ads API.

Each ad will have a corresponding landing page on our website. The Ad and the landing page should share a thematic concept and visual style, they should feel connected.

Help us architect a program to automatically produce ads and landing pages at scale. The while pipeline will need to:
  - connect to the real facebook ads API and manage posting and collecting data each ad
  - take a small amount of human input for direction
  - Use web search to find inspiration for creative ad approaches
  - generate entirely new unique and varied creative ad concepts that fit the product of our website, and demonstrate changing variety of creative concept each time.
  - generate landing pages for the ads using pure html and css to mock up the visual, which will later be converted to real pages in our web app

Please outline what this system should look like, how should we separate the services and what will implemenation require? The next step will be to produce a detailed implementation plan for each component.

Write the plan for the proposed system into agents-v1/plans/system-design-v1.md