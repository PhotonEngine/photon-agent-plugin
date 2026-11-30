---
title: Multi Climb Tutorial
url: https://doc.photonengine.com/fusion/v2/tutorials/multi-climb
product: fusion
version: v2
language: en-us
description: "The Multi Climb sample is a first-person parkour racing game which demonstrates how to make use of client prediction, lag compensation, the Simple & A"
timestamp: 2026-03-05
---

# Multi Climb Tutorial

## Overview

The **Multi Climb** sample is a first-person parkour racing game which demonstrates how to make use of client prediction, lag compensation, the [Simple](../addons/simple-kcc.md) & [Advanced](../addons/advanced-kcc/overview.md) KCCs and more in a server authoritative context.

You can either download the completed project and poke around, or you can download the starter project and follow along with the video tutorial series as we build the whole thing. Downloads are also available for the state of the project at the end of each video.

The goal of the game is simple: be the first to reach the top of the course. You have various tools at your disposal to accomplish this, including a grappling hook, double jumping and a short glide ability to catch you if you fall. You can also slow your opponents down by briefly disabling platforms beneath their feet, by temporarily immobilizing them or by giving them a good shove to throw them off!

## Download

### Starter Project

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.0.0</td><td>May 10, 2024</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-multi-climb-starter-project-2.0.0.zip?pre=sp">Fusion Multi Climb Starter Project 2.0.0</a></td></tr></tbody></table>


## Tutorial #1

In this first video, we go over the process of getting a Fusion app ID and then—using the starter project as a base—we set up a connection, spawn players and implement basic player movement. By the end you'll be able to join a friend's lobby and see each other moving around!

[Watch video](https://www.youtube.com/embed/Xy29QWxQ9Wo?autoplay=0&origin=https://photonengine.com)

### Download - Part 1

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.0.0</td><td>May 10, 2024</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-multi-climb-video-one-2.0.0.zip?pre=sp">Fusion Multi Climb Video One 2.0.0</a></td></tr></tbody></table>


## Tutorial #2

In the second video we set up a proper game loop that includes determining the winner, starting and restarting the game when all players are ready, and displaying players' progress on a leaderboard. We also fix some jitter and input delay related to the player rotation.

[Watch video](https://www.youtube.com/embed/rj0DaT8v17A?autoplay=0&origin=https://photonengine.com)

### Download - Part 2

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.0.0</td><td>May 10, 2024</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-multi-climb-video-two-2.0.0.zip?pre=sp">Fusion Multi Climb Video Two 2.0.0</a></td></tr></tbody></table>


## Tutorial #3

In the third video we switch from the Simple KCC to the Advanced KCC and use its additional customizability to implement three new movement abilities: double jumping, grappling and gliding. We also add jump pads and extend the course to make the level bigger.

[Watch video](https://www.youtube.com/embed/Wa0Xw-6JiUc?autoplay=0&origin=https://photonengine.com)

### Download - Part 3

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.0.0</td><td>May 28, 2024</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-multi-climb-video-three-2.0.0.zip?pre=sp">Fusion Multi Climb Video Three 2.0.0</a></td></tr></tbody></table>


## Tutorial #4

In the fourth and final video we fix a jitter issue with the glide ability and we implement three new PvP combat abilities: breaking blocks, caging other players, and shoving other players.

[Watch video](https://www.youtube.com/embed/wvA7uV8avu4?autoplay=0&origin=https://photonengine.com)

### Download - Part 4

<table><thead><th>Version</th><th>Release Date</th><th>Download</th></thead><tbody><tr><td>2.0.2</td><td>Nov 05, 2024</td><td><a href="https://downloads.photonengine.com/download/fusion/fusion-multi-climb-video-four-2.0.2.zip?pre=sp">Fusion Multi Climb Video Four 2.0.2</a></td></tr></tbody></table>
