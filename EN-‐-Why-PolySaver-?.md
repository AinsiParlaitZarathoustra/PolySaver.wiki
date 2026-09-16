I created PolySaver in May–June 2026 with a very clear ambition: to let anyone download almost any video from almost any website, simply and for free.

I have been downloading videos from the internet for a long time, and I was always frustrated that I could never find a piece of software that met all three of these requirements:

- no advertising;
- free and unlimited use;
- a simple, easy-to-understand interface.

The best tools sometimes met two of these requirements, but never all three. PolySaver was born from that realization.

## Building the project

Creating a downloader in Rust was not an obvious choice. I still had little experience with the language, as most of my previous projects had been developed in Python. I therefore had to adapt to an entirely new ecosystem.

Fortunately, a Rust wrapper for yt-dlp already existed, so I did not need to reinvent the download engine. To offer a wide range of formats, I could also rely on FFmpeg, which I was already familiar with through Python.

The engine was therefore already taken care of. What remained was choosing the best libraries to build the user interface.

I initially chose Svelte because it was fast, simple and visually appealing. Disappointed with the final result, I later decided to migrate to React. React is often described as more complex and less efficient, but that was not my experience. I naturally chose MUI because its visual style was closer to what I wanted, even though I had been advised to use shadcn instead for its modularity.

The React and MUI interface perfectly matches my vision for PolySaver: **simple, clean and powerful**.

## Evolving through each release

All these changes happened progressively, over the course of several releases.

Version 1.0, the first version published in this repository, was simple and rudimentary. Version 1.5 built another layer of features on top of it, including subtitles and quick downloads.

Then, during August, I decided to start almost entirely from scratch to create version 2.0. This new foundation, built with React and MUI, was more mature and efficient. However, I was still not completely satisfied with it. I therefore worked on version 2.5 to fix numerous small issues and add several new features.

I am proud of what has already been built, as well as what is still to come. For now, I am the project's only contributor, and I would love for other people to join me.

PolySaver has already received several dozen downloads and a number of stars on GitHub, largely thanks to Reddit. I would like that momentum to continue, and I will do everything I can to make it happen.

## A simple ambition

My ambition is to make downloading videos from the internet easy. Above all, users want two things: they want it to work, and they want to understand immediately how to use it. PolySaver aims to meet this very practical need.

I also intend to create and publish several benchmarks to measure and compare PolySaver's performance across different versions. Naturally, these results will need to be interpreted with care: most of a downloader's performance also depends on external factors that I cannot control, such as yt-dlp, the source platforms and network quality.

PolySaver is the second project I have published on GitHub, after Néomeca, a video-tracking application designed to replace AviMeca. Looking at it again today, I believe there is still a great deal that could be done with it and that the project has genuine potential in academic and educational settings.

## A word about “vibe coding” and artificial intelligence

There has been a great deal of discussion about *vibe coding*, particularly on GitHub. Today, many developers choose to entrust a significant part of the programming process to artificial intelligence. I am one of them.

However, I want to be very clear: I am extremely demanding when it comes to quality, and the entire logic of my software is built upon my decisions and my vision.

I see the developer as an airline pilot in the age of autopilot. Pilots no longer need to hold the controls throughout the entire flight. But in the event of a crisis, a malfunction or an unexpected problem, they must be even more vigilant and competent to ensure the safety and comfort of their passengers.

As developers, we must evolve in the same way. We must become even more demanding about product vision, quality standards, code reliability and readability.

We need to embrace the shift brought about by artificial intelligence. It can free us from some repetitive work and allow us to devote more time and attention to what truly matters.

I must also acknowledge that I would never have been able to write more than 20,000 lines of code by myself, this quickly and to the same standard. When you are an independent volunteer developer, building and then maintaining projects of this scale is extremely difficult. I therefore prefer to see AI as an assistant that helps solve this problem, rather than as a substitute for a developer's judgment, responsibility or standards.

## What comes next

That is my vision for PolySaver and for software development.

This wiki is intended to grow and evolve alongside the project.
