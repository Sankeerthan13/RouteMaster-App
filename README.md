
## 📍 RouteMaster App

**RouteMaster** is a mobile application built with **React Native (Expo)** that serves as a realtime traffic-congestion prediction client. It connects to a backend traffic-prediction API, displays interactive maps and traffic insights, and helps users visualize traffic conditions in near-real time. 

### 🚀 Features

* Live traffic congestion predictions via a backend API
* Interactive map interface for visualizing traffic conditions
* Built with **Expo / React Native** for cross-platform (iOS & Android) deployment
* Lightweight, mobile-first UI focused on traffic insights

### 🛠 Tech Stack

* React Native + Expo (JavaScript) 
* Map integration 
* HTTP/REST communication with the traffic-prediction backend
* Client-side state management & UI for traffic data display

### 🔍 How It Works

1. User opens the app and grants necessary location/permissions.
2. The app fetches traffic-prediction data from the backend API.
3. Data is visualised on an interactive map, along with congestion levels.
4. The app updates in near-real-time to reflect changing traffic conditions.

### 📂 Use Cases

* Real-time navigation aid with traffic-congestion awareness
* City traffic-monitoring companion for mobile users
* Insight generation for commuters, drivers, urban planners



This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   npm install
   ```

2. Start the app

   ```bash
    npx expo start
   ```

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

## Get a fresh project

When you're ready, run:

```bash
npm run reset-project
```

This command will move the starter code to the **app-example** directory and create a blank **app** directory where you can start developing.

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

