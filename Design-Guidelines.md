# The following are guidelines on the design colours used for the project.

## Current tailwind.config:
```
module.exports = {
  purge: ['./src/**/*.{html,ts}'],
  darkMode: false, // or 'media' or 'class'
  theme: {
    extend: {},
    colors: {
      transparent: 'transparent',
      current: 'currentColor',
      pink: {
        light: '#F6668F',
        DEFAULT: '#EE0258',
      },
      gray: {
        background: '#191716',
        component: '#252525' ,
        DEFAULT: '#323232',
        light: '#454549',
        verylight: '#D9D9D9',
      }
    }
  },
  variants: {
    extend: {},
  },
  plugins: [
    require('@tailwindcss/forms'),
  ],
}
```

## Pink colours

```
pink: {
        light: '#F6668F',
        DEFAULT: '#EE0258',
      }
```

### Light Pink
**Use:** 
* Light mode backgrounds

**Example:**
* ![light-pink-example](https://github.com/COS301-SE-2024/ECHO/assets/160711236/6abf75b3-1b56-4354-a0ed-7ee7e9ac038e)

### Default Pink
**Use:**
* Logo
* Emphasis for important icons

**Example:**
* ![default-pink-example](https://github.com/COS301-SE-2024/ECHO/assets/160711236/892a56e4-24f2-47f5-be59-5571f43e37ae)

## Gray colours

```
gray: {
        background: '#191716',
        component: '#252525' ,
        DEFAULT: '#323232',
        light: '#454549',
        verylight: '#D9D9D9',
      }
```

### Background Gray
**Use:**
* Dark mode backgrounds

**Example:**
* ![background-gray-example](https://github.com/COS301-SE-2024/ECHO/assets/160711236/dbed1f82-e826-454f-9336-15dcf013713b)


### Component Gray
**Use:**
* Grouped components
* Individual component backgrounds

**Example:**
* ![component-gray-example](https://github.com/COS301-SE-2024/ECHO/assets/160711236/d21e16e8-63e9-42df-ba1d-1f333a48e2d4)


### Default Gray
**Use:**
* Mobile application background
* Darkest components on desktop pages (e.g. "Now playing")

**Example:**
* ![default-gray-example](https://github.com/COS301-SE-2024/ECHO/assets/160711236/4ccc6c6a-b0f6-45f3-aabd-3d13c70e091f)

### Light Gray
**Use:**
* Small components that need to stand out on dark backgrounds

**Example:**
* ![light-gray-example](https://github.com/COS301-SE-2024/ECHO/assets/160711236/844f296c-40fc-4e38-94ae-597e54027bf5)


## Very Light Gray
**Use:**
* Dark mode components that should be "white"
* Components that need to stand out a lot against dark backgrounds

**Example:**
* ![verylight-gray-example1](https://github.com/COS301-SE-2024/ECHO/assets/160711236/9c97a799-e65b-456f-9dd6-945477c9112d)





