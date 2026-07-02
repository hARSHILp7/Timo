# Timo

Timo is a clock application built with React Native, focused on fast, distraction-free time tools. This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Features

- ⏱️ **Stopwatch** — track elapsed time with lap support
- ⏲️ **Timer** — set a countdown and get notified when it ends

More features (alarms, world clock) may be added in future releases.

## Tech Stack

- [React Native](https://reactnative.dev/) with [Expo](https://expo.dev/)
- JavaScript / TypeScript
- [File-based routing](https://docs.expo.dev/router/introduction) via Expo Router

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org) (LTS)
- Android Studio with an emulator configured (see [Set Up Your Environment](https://reactnative.dev/docs/set-up-your-environment))

### Get started

1. Clone the repo and install dependencies

   \`\`\`bash
   git clone https://github.com/<your-username>/Timo.git
   cd Timo
   npm install
   \`\`\`

2. Start the app

   \`\`\`bash
   npx expo start
   \`\`\`

In the output, you'll find options to open the app in a:

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

Press \`a\` in the terminal to launch on the Android emulator.

You can start developing by editing the files inside the **app** directory. This project uses file-based routing.

## Get a Fresh Project

When you're ready, run:

\`\`\`bash
npm run reset-project
\`\`\`

This command will move the starter code to the **app-example** directory and create a blank **app** directory where you can start developing.

### Other setup steps

- To set up ESLint for linting, run \`npx expo lint\`, or follow the guide on ["Using ESLint and Prettier"](https://docs.expo.dev/guides/using-eslint/)
- If you'd like to set up unit testing, follow the guide on ["Unit Testing with Jest"](https://docs.expo.dev/develop/unit-testing/)
- Learn more about the TypeScript setup in this template in the guide on ["Using TypeScript"](https://docs.expo.dev/guides/typescript/)

## Learn More

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with the [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

## Join the Community

Join the community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View the open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.