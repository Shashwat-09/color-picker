# Color picker for real objects

Hold something up to the screen and get its color code. The site is one file, `index.html`, with nothing to build.

- **Windows, Linux, phones, Macs without True Tone:** the screen flashes white, black, white and the webcam measures what bounces back, compared with white paper.
- **MacBooks with True Tone:** the page shows the command for [nocamera](https://github.com/os6/nocamera) by Cody Collier (MIT), which reads the light sensor with the camera off. Browsers can't reach that sensor.

The camera only works over `https`, on `localhost`, or when the file is opened directly.

## License

[MIT](LICENSE)
