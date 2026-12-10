# Strudel Reactor

A React app for live-coding music with [Strudel](https://strudel.cc). DJ controls switch instruments and effects on and off by rewriting the song's pattern text before it plays. Settings save to and load from a JSON file, and a D3.js graph shows each instrument's level as the music plays.

Built for the Web Technology course at the University of South Australia in 2025, on a starter template provided by the course ([Mittans/strudel_reactor](https://github.com/Mittans/strudel_reactor)). The commits from 4 November 2025 onwards are mine.

## Getting started

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Demonstration Video

Watch my demonstration here: (https://youtu.be/is_XB4p4WB4)

## DJ Controls Explanation

### Instrument Toggles
- **Pµ1$Ξ_§YN7H**: Turns the pulse synth instrument on/off - this is the main rhythmic synth sound
- **H1_H∆7$**: Toggles the hi-hat percussion - adds the high-end rhythm pattern
- **5µPΞR$∆W**: Controls the supersaw pad - provides atmospheric background texture
- **B∆$$_L1NΞ**: Enables/disables the bassline - the low-end foundation of the track
- **R∆ND0M_MΞL0D¥**: Toggles the random melody generator with customizable number parameter

### Distortion Controls (Bassline Section)
- **D1570R710N_∆M0µN7**: Slider controlling the intensity of distortion effect (range: 0.2 - 4.0)
- **D1570R710N_CµRVΞ**: Adjusts the distortion curve shape (range: 0.1 - 0.7)
- **Distortion Switch**: Master toggle to enable/disable all distortion effects on the bassline

### Global Controls
- **V0|µMΞ**: Master volume slider for the entire mix (range: 0 - 2)
- **$∆VΞ_$Ξ77IΝG$**: Exports all current DJ settings to a JSON file for later use
- **L0∆D_$Ξ77IΝG$**: Imports previously saved settings from a JSON file
- **∆µD10_LΞVΞL$_GR∆PH**: Opens a D3.js visualization showing real-time audio levels for each instrument

### Playback Controls
- **PL∆¥**: Starts audio playback with current settings
- **$70P**: Stops audio playback

## Bonus Points - Music Knowledge

I want to claim the music bonus points. To understand how Strudel's coding syntax works, I watched the Deep Acid tutorial by Switch Angel on YouTube (https://www.youtube.com/watch?v=HkgV_-nJOuE). 

By following along with this tutorial, I learned how Strudel's pattern notation and audio synthesis functions work. This helped me understand:
- How to structure musical patterns using Strudel's syntax
- The relationship between different audio parameters (gain, distortion, filters)
- How to layer multiple instruments using orbit channels

After understanding all of this, I created my own version of the switch angel song  with additional instruments and modified most of the parameter values and settings to create a unique sound.

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
