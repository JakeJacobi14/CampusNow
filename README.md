# CampusNow

- [Devpost](https://devpost.com/software/campusnow)
- [Demo Video](https://www.youtube.com/watch?v=NDS8s3Lm3n4&time_continue=17&source_ve_path=MjM4NTE&embeds_referring_euri=https%3A%2F%2Fdevpost.com%2F)

The ultimate digital guide to Purdue University! CampusNow is a live interactive map showing real-time busyness levels, user-reported alerts, and detailed info for every building on campus.

Built in 24 hours for a hackathon.

## Inspiration

We were inspired by Waze and how crowd-sourced, real-time updates make a platform more useful for everyone. We wanted to combine features from several existing tools such as dining hall menus, an interactive campus map, building info, and location-based comments all into one place.

## What It Does

CampusNow features a live interactive map showing building locations, real-time busyness levels for spots like libraries, recreational areas, and parking garages, and user-reported alerts for things like free food or campus events. It also includes detailed info on academic halls, residential buildings, dining courts, and other campus buildings, aiming to make navigating campus life smarter and more connected.

## How We Built It

We built CampusNow using Firebase alongside Google's Gemini, which significantly accelerated our development process. A large portion of the implementation was AI-assisted given the 24-hour build window. The app is a full-stack, server-rendered application built with Next.js, React, and TypeScript. The UI uses Tailwind CSS and ShadCN UI, the backend runs on Firestore for real-time data storage with Firebase App Hosting for deployment, and the interactive map was implemented with Leaflet.js.

## Challenges

The biggest challenge was designing Firestore security rules that allowed any user to submit a real-time activity report (with a public report capability) while still preventing anyone from reading, modifying, or deleting other data. Our initial rules were too restrictive, so we refactored them to balance open contribution with data integrity.

## Accomplishments

We're proud of getting a working crowd-sourced database live, where user reports actually update each building's real-time activity level. It took real trial and error to land on the correct security rules. We're also proud of the custom interactive Leaflet.js map that dynamically reflects real-time report data as the app's central interface.

## What We Learned

None of us had used Firebase before this project, so we learned its core features, database setup, and debugging together as a team under real time pressure. We also learned how to move from an idea, to a concrete design, to a feature map, to a finished working product all within 24 hours.

## What's Next

- Incentives for making busyness reports (points, badges, profile flair)
- Moderation tools: a filter for inappropriate messages and an admin system to manage users/content
- Expanding CampusNow beyond Purdue to other campuses

## Built With

Firebase · Firebase App Hosting · Firestore · Leaflet.js · Lucide React · Next.js · React · ShadCN UI · Tailwind CSS · TypeScript

## Team

Built during a 24-hour hackathon by Jake Jacobi, Nathan Simpson, Saahil Bakhru, and Daniel Ludwig

## Status

Hackathon submission + heavily AI-assisted (Gemini in Firebase Studio) given the tight build window, prioritizing a working demo over hand-written implementation.
