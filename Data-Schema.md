# Data Schema

_Work in Progress_

```
Projects:
  images: [{
      Figure: Figure
      priority: int
    }]
  client: string
  description: string/text
  Services: [!Service]
  Service Subtypes: [Service Subtypes]


Services
  name: string (e.g. Land Consulting)
  subtypes: [Service Subtype]
  projects: [Projects]
  description: text
  image: Figure

Service SubTypes
  name: string

Figure:
  href: link (image?)
  name: string
  alt: string
  caption: string
  project: Project

People:
  Name: string
  Credentials: text
  Image: Figure
```
