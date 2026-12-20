[![Dharmveer Singh — Backend Developer](./assets/backend-lab.webp)](https://portfolio-ochre-tau-83l9otq44u.vercel.app/)

<p align="center">
  <a href="https://portfolio-ochre-tau-83l9otq44u.vercel.app/"><b>Portfolio</b></a> ·
  <a href="https://portfolio-ochre-tau-83l9otq44u.vercel.app/lab"><b>3D Lab</b></a> ·
  <a href="https://portfolio-ochre-tau-83l9otq44u.vercel.app/blog"><b>Blog</b></a> ·
  <a href="https://www.linkedin.com/in/dharmveer-singh-34212732a/"><b>LinkedIn</b></a>
</p>

I build **Node.js** APIs in **TypeScript** and run them on Linux with Docker. I turned my portfolio into a 3D lab so you can follow a request from the browser to the database.

### <img src="./assets/cube.svg" width="26" align="absmiddle" alt=""> &nbsp;Trace a request

<p>
  <a href="https://portfolio-ochre-tau-83l9otq44u.vercel.app/lab">
    <img src="./assets/request-flow.svg" width="100%" alt="Open the 3D lab. Node.js reads from MongoDB on a cache miss and returns the saved result from Redis on a cache hit.">
  </a>
</p>

Send `GET /api/project` twice in [the 3D lab](https://portfolio-ochre-tau-83l9otq44u.vercel.app/lab). The first read fills the cache. Redis serves the second.

### <img src="./assets/folder.svg" width="26" align="absmiddle" alt=""> &nbsp;Selected projects

- **[Backend Lab](https://github.com/dharmveer-nullpointer/Portfolio/tree/main/frontend/src/data)** · The simulation behind the lab, from load balancing to cache invalidation.
- **[Null Room](https://github.com/dharmveer-nullpointer/Null-Room)** · A chat app in progress with Express, bcrypt, and MongoDB for sign-up and login.
- **[EquityMine](https://github.com/dharmveer-nullpointer/equityMine)** · A Next.js dashboard where admins can track client inquiries.

### <img src="./assets/notebook.svg" width="26" align="absmiddle" alt=""> &nbsp;Backend notes

- [Caching Node.js APIs with Redis](https://portfolio-ochre-tau-83l9otq44u.vercel.app/blog/building-resilient-apis-with-redis)
- [How Docker networking works](https://portfolio-ochre-tau-83l9otq44u.vercel.app/blog/mastering-docker-networking)
- [bcrypt vs. bcryptjs in Node.js](https://portfolio-ochre-tau-83l9otq44u.vercel.app/blog/bcrypt-vs-bcryptjs)
