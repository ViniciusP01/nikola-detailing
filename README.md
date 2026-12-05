# Nikola Professional Detailing

Site de uma empresa de estética automotiva no norte da Virgínia (EUA). Ela faz detalhamento, película de proteção de pintura (PPF) e vitrificação, e também cuida de aviões, barcos e frotas.

Site no ar: [nikola-site-seven.vercel.app](https://nikola-site-seven.vercel.app/)

![Página inicial do site da Nikola](imagens/hero.jpg)

O código pertence ao cliente e não é público. Este repositório descreve o projeto e a minha parte nele.

## O que o cliente pediu

O dono cuida de carros de luxo e de jatos, e queria um site com o mesmo nível de acabamento. O site tinha que levar o visitante a ligar ou pedir orçamento, avisar o dono na hora e aparecer no Google em cada cidade atendida (Sterling, Ashburn, Leesburg, McLean, Tysons e outras).

## Como ficou

### Páginas geradas a partir de um arquivo

Escrevi um gerador de site em Node.js em vez de usar um framework. Telefone, endereço, serviços e cidades atendidas ficam num único `content.json`, e o build monta as 38 páginas: serviços, especialidades, cidades, contato, FAQ, avaliações e vale-presente. Quando um dado muda no arquivo, todas as páginas que usam esse dado mudam juntas.

### Formulário de orçamento

O formulário manda os dados para uma função serverless na Vercel (`/api/lead`). A função:

1. recebe até 3 fotos do carro, com limite de 4 MB cada;
2. valida os campos, descarta spam e converte o telefone para o formato E.164;
3. manda um SMS para o dono e outro de confirmação para o cliente, pelo Twilio;
4. envia um e-mail com os detalhes pelo Resend;
5. registra o contato no CRM por webhook, junto com `gclid` e `utm_*`, para o dono saber qual anúncio trouxe cada cliente.

### Carro em 3D

O site tem um carro em 3D feito com Three.js, que o visitante pode girar e ver com as peças separadas. Na página inicial, ele escolhe a cobertura de película (frente, frente completa ou carro inteiro) e vê a película aparecer no modelo.

O modelo original era pesado demais para a web. Converti de FBX para glTF e usei o gltf-transform para juntar vértices, simplificar a malha, converter as texturas para WebP e comprimir com meshopt. O arquivo final tem 6,4 MB e cerca de 400 mil triângulos.

![Carro em 3D com a película de proteção na frente](imagens/builder.jpg)

### Vídeo e animação

Os vídeos do topo são cortados por scripts com ffmpeg, numa versão para computador e outra para celular. As animações usam anime.js: títulos que aparecem letra por letra, contadores, parallax e blocos que entram conforme a página rola. Se o sistema do visitante pede menos movimento, a página já aparece pronta, sem animação.

### SEO local

Cada página tem título e descrição próprios e dados estruturados em JSON-LD (`AutomotiveBusiness`, `Service`, `FAQPage`, `BreadcrumbList`, `VideoObject` e `WebSite`). As imagens de compartilhamento (1200×630) são geradas no build. Também corrigi a hierarquia de títulos e escrevi um script que confere o HTML final.

## Telas

| Serviços | Especialidades |
|---|---|
| ![Seção de serviços](imagens/services.jpg) | ![Seção de especialidades: carros, motos, aviões, barcos e frotas](imagens/expertise.jpg) |

## Arquitetura

```mermaid
flowchart LR
    C[content.json] --> B[build.mjs<br/>gerador em Node.js]
    M[scripts ffmpeg<br/>vídeos] --> B
    G[pipeline 3D<br/>FBX → glTF otimizado] --> B
    B --> S[38 páginas estáticas]
    S --> V[Vercel<br/>cache imutável nos assets]

    F[Formulário] --> L[/api/lead<br/>função serverless/]
    L --> T[Twilio<br/>SMS]
    L --> R[Resend<br/>e-mail]
    L --> CRM[CRM<br/>webhook + UTMs]
```

## Stack

JavaScript e Node.js, funções serverless na Vercel, Twilio, Resend, webhooks, Three.js, gltf-transform, anime.js, esbuild, ffmpeg, sharp, HTML e CSS.

## Minha parte

Fiz o projeto inteiro: o gerador do site, a função do formulário com as integrações, o carro em 3D e a otimização do modelo, os scripts de vídeo, as animações e o SEO.
