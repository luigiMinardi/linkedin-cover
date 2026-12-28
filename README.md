# My Linkedin cover "generator"

![Result of the linkedin cover generation](./assets/linkedin-cover-1584x396.png)

I'm calling generator for a lack of a better word. This is just a webpage where
I define which icons I want and have a script to transform it into the cover
image.

# This requires a server to be run

Easiest way is having python and doing

```sh
python3 -m http.server 8080 --bind 0.0.0.0
```

I searched for the icons of the tech I use on:
- https://devicon.dev
- https://simpleicons.org  
The ones I didnt find (turso) I got from their website:
- https://turso.tech/brand

## How to use

If linkedin ever change their sizes for the cover edit those variables on the
script.
```js
const W = 1584, H = 396;
```

On the css there's the bg color.
```css
background-color: #403d52;
```

The script make so that the grid wraps based on how many items you have.

I did not test with overflowing numbers of items as it's not my use case.

Click the icons while at the webpage (at `0.0.0.0:8080`) it should create the
image and prompt you to download it.

If either/all CDN's being used stop working the script has a dependency on this
repo:
- https://github.com/bubkoo/html-to-image
