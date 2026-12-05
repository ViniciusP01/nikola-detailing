# Nikola Professional Detailing: site e captação de clientes

Site de uma empresa de estética automotiva de alto padrão no norte da Virgínia (EUA). Ela faz detalhamento, película de proteção de pintura (PPF), vitrificação e cuidados com aviões, barcos e frotas.

**Ver o site:** [nikola-site-seven.vercel.app](https://nikola-site-seven.vercel.app/)

![Página inicial do site da Nikola](imagens/hero.jpg)

> O código é do cliente e fica privado. Este repositório mostra o projeto: o objetivo, a arquitetura e o que eu desenvolvi.

---

## O problema

O cliente precisava de um site que:

- passasse a sensação de serviço premium, à altura de quem cuida de carros de luxo e jatos;
- fizesse o visitante **ligar ou pedir orçamento**, e avisasse o dono na hora;
- aparecesse no Google para cada cidade atendida (Sterling, Ashburn, Leesburg, McLean, Tysons…).

## A solução

### 38 páginas geradas a partir de um arquivo de conteúdo
Em vez de usar um framework, escrevi um **gerador de site em Node.js**. Telefone, endereço, serviços e áreas atendidas ficam num único `content.json`, e o build monta as páginas de serviços, especialidades, cidades, contato, FAQ, avaliações e vale-presente. Mudou um dado? Ele muda em todas as páginas.

### Formulário que vira cliente (back-end)
O formulário de contato manda os dados para uma **função serverless** na Vercel, que:

1. lê o envio com upload de até 3 fotos do carro (4 MB cada);
2. valida os campos, filtra spam e padroniza o telefone no formato internacional (E.164);
3. manda **SMS para o dono** e **SMS de confirmação para o cliente** (Twilio);
4. manda **e-mail** com os detalhes (Resend);
5. salva o contato no **CRM** por webhook, junto com os parâmetros de campanha (`gclid`, `utm_*`), para medir quais anúncios trazem cliente.

### Showroom 3D
Uma página com o carro em 3D (Three.js) onde dá para girar o carro e ver as peças separadas. O modelo original era pesado demais para a web, então montei um processo de otimização: converti de FBX para glTF e, com o gltf-transform, juntei vértices, simplifiquei a malha, reduzi e converti as texturas para WebP e comprimi com meshopt. O resultado ficou com **6,4 MB e cerca de 400 mil triângulos**.

![Carro em 3D mostrando a película de proteção na frente](imagens/builder.jpg)

### Vídeo e animação
- O vídeo do topo é cortado automaticamente por scripts com **ffmpeg**, em versões para computador e celular
- As animações usam **anime.js**: títulos que surgem letra por letra, números que contam, efeito parallax e revelação ao rolar a página
- Quem configurou o sistema para **reduzir movimento** vê a página já pronta, sem nenhuma animação

### SEO local
- Configuração central de SEO, com título e descrição únicos em cada página
- Dados estruturados (JSON-LD): `AutomotiveBusiness`, `Service`, `FAQPage`, `BreadcrumbList`, `VideoObject` e `WebSite`
- Imagens de compartilhamento (1200×630) geradas automaticamente para cada página
- Hierarquia de títulos corrigida e um script que audita o HTML final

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

**JavaScript / Node.js** · funções serverless (Vercel) · Twilio · Resend · webhooks · Three.js · gltf-transform · anime.js · esbuild · ffmpeg · sharp · HTML · CSS

## O que eu fiz

Fiz o projeto inteiro: o gerador do site, a função do formulário com as integrações, o showroom 3D e a otimização do modelo, os scripts de vídeo, as animações e o SEO.
