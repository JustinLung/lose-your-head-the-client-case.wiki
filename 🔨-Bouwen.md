Na de ontwerpfase, ben ik verder gegaan naar de bouwfase. Tijdens dit project ben ik bezig geweest met Sveltekit en Hygraph. Ook heb ik een library gebruikt genaamd GSAP (Greensock Animation) voor animaties.

## Sveltekit
"SvelteKit is a framework for building web applications of all sizes, with a beautiful development experience and flexible filesystem-based routing." 

## Hygraph
Aangezien FDND nog geen Prismic.io lisence heeft, hebben wij bij FDND een ander headless CMS gebruikt. Wij hebben het Headless CMS Hygraph gebruikt. Hierbij worden de tabellen met behulp van GraphQL gefetched. Dit was voor mij de eerste keer dat ik met behulp van GraphQL data probeer te krijgen en te renderen op een website.

## Mijn Code
Hieronder zie je een voorbeeld van wat code die ik heb geschreven voor dit project.

### GraphQL data 
Hieronder zie je een manier hoe ik data ophaal via HyGraph met behulp van GraphQL. Ook is dit gedaan met Typescript. Typescript is strictly typed Javascript.

![Code Hygraph Integratie](https://github.com/JustinLung/lose-your-head-the-client-case/blob/main/docs/hygraph.png?raw=true)

### GSAP
Hieronder zie je wat voorbeeld code hoe ik mijn animaties heb gemaakt met behulp van de Greensock Animation Library. Aangezien ik al wat ervaring had met GSAP, ging dit wat sneller dan gedacht.

## Error States
Tijdens het maken van dit project, heb ik een error state ontwikkelt, waarbij de gebruiker een bericht meekrijgt over dat er een pagina niet bestaat, of dat iets fout is met headless cms. 

![Error 404](https://github.com/JustinLung/lose-your-head-the-client-case/blob/main/docs/status-400.png?raw=true)
![Error 500](https://github.com/JustinLung/lose-your-head-the-client-case/blob/main/docs/status-500.png?raw=true)

![Sveltekit + GSAP](https://github.com/JustinLung/lose-your-head-the-client-case/blob/main/docs/sveltekit-gsap.png?raw=true)

Na de bouwfase ben ik verder gegaan naar de testfase.