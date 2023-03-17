This document seeks to give a shallow overview of how our frontend structure has changed through the times, starting with our newest setup first. This list is based on our general projects based on a boilerplate - we also sometime do projects not based in boilerplates.

**A general note on repositories:** [BitBucket](https://bitbucket.org/skybrud/) used to be our main place for solutions, but we moved to [GitHub](https://github.com/Limbo-works). If a repo exists both places, it's because it has been moved and the GitHub one will be the right one. Always start with checking GitHub first.

## 2023: Nuxt 3 and Tailwind 3 + Limbo Citi Baseline split from other projects
**Keywords: Nuxt 3, Tailwind 3, BEM, Docker, Umbraco, Prismic**

Projects start from the [Frontend-Boilerplate](https://github.com/limbo-works/Frontend-Boilerplate)(for example [Danish Crown](https://github.com/limbo-works/danish-crown-internal-websites-umbraco-10)) and municipalities start from (no municipalities started yet so and no boilerplate has been made). Components and other things reused across projects are split out into their own repos and packages, so that they may be updated with a single source of truth. Similarly we use the [Limbo.Nuxt.Core](https://github.com/limbo-works/Limbo.Nuxt.Core) for our base setups which are then used by the boilerplates.

While we still use Umbraco as CMS for most of our solutions, we have started using [Prismic](https://prismic.io/) for smaller sites including our [own website](https://www.limbo.works/).

## 2022: Nuxt 2 and Tailwind 2 + Limbo Citi Baseline split from other projects
**Keywords: Nuxt 2, Tailwind 2, BEM, Docker**

Projects start from the [nuxt-boilerplate (5.0+)](https://github.com/limbo-works/nuxt-boilerplate)(no examples yet) and municipalities start from the [Limbo-Citi-Frontend-Boilerplate (1.0+)](https://github.com/limbo-works/Limbo-Citi-Frontend-Boilerplate) (for example [Slagelse Kommune](https://github.com/limbo-works/Slagelse-Kommune-Website-Umbraco-9)).

We are also separating backend and frontend more, and the frontend is now being hosted in Docker containers.

## 2021: Nuxt 2 and Tailwind 1
**Keywords: Nuxt 2, Tailwind 1, BEM**

Projects start from the [nuxt-boilerplate (2.0+)](https://github.com/limbo-works/nuxt-boilerplate)(find and insert best example here).

**Important:** Some of the first projects of this era has shown to be very sluggish to build, as we were figuring out Tailwind and too many utilities were generated.

## 2020: Nuxt 2 and SCSS
**Keywords: Nuxt 2, SCSS, BEM**

Projects start from the [nuxt-boilerplate (1.0+)](https://github.com/limbo-works/nuxt-boilerplate)(find and insert best example here).

One example of this is [7540to - Tønder Kommune](https://github.com/limbo-works/toender-kommune-website-umbraco-8) 

### 2019: BEM Naming Conventions
**Keywords: BEM**

Sometime during this era we moved to using BEM naming conventions in our styling to avoid CSS reaching things it shouldn't reach.  
Read about BEM on [getbem.com](http://getbem.com/naming/).

## 2017: Vue 2 and SCSS
**Keywords: Vue 2, SCSS**

Projects start from the [Spa 2 - Boilerplate](https://bitbucket.org/skybrud/spa-2-boilerplate/src/master/).  
One of the last examples of these is [7244ha - Haderslev Kommune](https://github.com/limbo-works/haderslev-kommune-website-umbraco-7).

## AngularJS and SCSS | Page markup living primarily in the backend.  
**Keywords: AngularJS, SCSS, CSHTML**

The wild west of our projects. These come in many flavors. The Html output of these sites live in Cshtml files in the /dev/web/ folder. There are i many cases a markup folder with a lot of html files. These were used at the time of development for the frontenders to generate the markup they wanted the backend to setup. These are not used any more since many of them has been outdated by small changes implemented in straight in the cshtml files. 
Some Angular directives injects it's own html from templates, typically searches. These files are plain html files in the script folder. 

A feature of many of these is that the "subsites" inherit styling and html from the "main" solution. To "build" for development these use grunt and then a webproxy like charles to change the styles and script files. To get changes to CShtml files to show up you will need to run windows and have the solution built in Visual studio. 

These are some of the sites that are still actively developed:  
[6410ve - Vejle Kommune](https://github.com/limbo-works/Vejle-Kommune-Website-Umbraco-7)  
[5692da - DC intra](https://github.com/limbo-works/danish-crown-intranet-umbraco-7)  
[5056aa - Aabenraa Kommune](https://github.com/limbo-works/aabenraa-kommune-website-umbraco-7)  

