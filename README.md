# Documentação da sensive18 API

API de moderação de conteúdo e análise facial para desenvolvedores.
Modere imagem, vídeo e texto, leia texto de imagens, estime idade,
cadastre e compare rostos — tudo por requisições HTTP simples, com
resposta em JSON.

- **Site e área do cliente:** https://sensive18.caiomultiversando.com.br
- **URL base da API:** `https://sensive18.caiomultiversando.com.br/v1`
- **Formato:** JSON. Uploads em `multipart/form-data`, URL pública ou Base64.
- **Privacidade:** nada do que você envia fica armazenado. A API processa
  a requisição e devolve o resultado; imagem, vídeo, áudio, texto e
  template facial não são guardados no servidor.

## Como começar

1. Crie sua conta em https://sensive18.caiomultiversando.com.br
2. Compre um pacote de requests na aba **Planos**.
3. Crie uma chave de API na área do cliente. A chave é exibida uma única
   vez — guarde-a no seu servidor, nunca no código do navegador.
4. Faça sua primeira chamada:

```bash
curl -X POST https://sensive18.caiomultiversando.com.br/v1/imagem/moderar \
  -H "Authorization: Bearer s18_live_SUA_CHAVE" \
  -H "Content-Type: application/json" \
  -d '{"base64": "iVBORw0KGgoAAAANSUhEUg..."}' 
```

Resposta:

```json
{
  "ok": true,
  "data": {
    "isSafe": true,
    "explicitScore": 0.0377,
    "topCategory": "Neutral"
  },
  "meta": { "cost": 1, "balanceRemaining": 499 }
}
```

Toda resposta segue o mesmo formato: `ok`, `data` com o resultado e
`meta` com o custo da chamada e o saldo restante. Em caso de erro,
`ok` é `false` e `error` traz `code` e `message` em português.

## Autenticação

Envie sua chave no cabeçalho de todas as chamadas:

```
Authorization: Bearer s18_live_SUA_CHAVE
```

Chave ausente, inválida ou revogada retorna `401 UNAUTHORIZED`.

## Planos e custo

Você compra um pacote de requests e cada função consome uma quantidade:

| Função | Custo |
| --- | --- |
| Moderação de imagem | 1 request |
| Moderação de texto | 1 request |
| OCR + texto | 2 requests |
| Classificação da imagem | 2 requests |
| Estimativa de idade | 2 requests |
| Cadastro facial | 3 requests |
| Comparação facial | 3 requests |
| Moderação de vídeo | 1 request por segundo de vídeo |
| Idade em vídeo | 1 request por segundo de vídeo |
| Moderação de áudio | 5 requests por minuto de áudio |

A duração de vídeo e áudio é detectada pela própria API — você não
precisa informar duração em nenhum parâmetro. Vídeos têm limite de
**5 minutos**; acima disso a chamada é recusada sem cobrança.

Regras do pacote:

- Conta nova começa com saldo zero; o saldo entra após a compra confirmada.
- Enquanto um pacote estiver vigente e com saldo, nova compra fica
  bloqueada. Se o saldo zerar antes do vencimento, a compra libera na hora.
- Se uma análise falhar do lado do servidor, o débito é estornado
  automaticamente.

Consulte saldo e consumo a qualquer momento:

```bash
curl https://sensive18.caiomultiversando.com.br/v1/saldo \
  -H "Authorization: Bearer s18_live_SUA_CHAVE"

curl https://sensive18.caiomultiversando.com.br/v1/uso \
  -H "Authorization: Bearer s18_live_SUA_CHAVE"
```

## Formas de enviar mídia

Nas rotas de imagem, o jeito principal é **Base64**: JSON com o campo
`base64` (aceita com ou sem o prefixo `data:image/jpeg;base64,`).
Alternativas: arquivo em `multipart/form-data` no campo `file`, ou URL
pública no campo `url`.

```bash
# Principal: Base64
curl -X POST https://sensive18.caiomultiversando.com.br/v1/imagem/moderar \
  -H "Authorization: Bearer s18_live_SUA_CHAVE" \
  -H "Content-Type: application/json" \
  -d '{"base64": "iVBORw0KGgoAAAANSUhEUg..."}'

# Alternativa: URL pública
curl -X POST https://sensive18.caiomultiversando.com.br/v1/imagem/moderar \
  -H "Authorization: Bearer s18_live_SUA_CHAVE" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://exemplo.com/foto.jpg"}'

# Alternativa: arquivo
curl -X POST https://sensive18.caiomultiversando.com.br/v1/imagem/moderar \
  -H "Authorization: Bearer s18_live_SUA_CHAVE" \
  -F "file=@foto.jpg"
```

Nas rotas de vídeo, envie arquivo (`file`) ou URL pública (`url`).
Para arquivos grandes, prefira upload de arquivo ou URL.

## Endpoints

Todos os endpoints de análise são `POST`. Cada um também aceita o
apelido em inglês indicado entre parênteses.

### Moderação de imagem — `POST /v1/imagem/moderar` (`/v1/images/moderate`)

Detecta conteúdo explícito (NSFW) numa imagem e devolve o nível de nudez.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `file` / `url` / `base64` | arquivo / texto | A imagem a analisar. |
| `threshold` | número 0–1 | Sensibilidade: bloqueia quando `explicitScore` passa desse valor. Padrão: o da sua aba Sensibilidade (0,8). |

```json
{ "isSafe": true, "explicitScore": 0.0377, "topCategory": "Neutral" }
```

### Moderação de vídeo — `POST /v1/video/moderar` (`/v1/videos/moderate`)

Analisa quadros do vídeo (até 5 minutos) e devolve o pior quadro encontrado.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `file` / `url` | arquivo / texto | O vídeo a analisar. |
| `threshold` | número 0–1 | Sensibilidade NSFW. |
| `frames` | inteiro | Quantos quadros analisar. |

```json
{ "isSafe": false, "explicitScore": 0.871, "topCategory": "Porn" }
```

### Moderação de texto — `POST /v1/texto/moderar` (`/v1/text/moderate`) — em breve

Modera texto em português e inglês: palavrões, ofensas e suas palavras
personalizadas da aba Sensibilidade.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `text` | texto | Mensagem a analisar, até 20.000 caracteres. |

```json
{ "isSafe": false, "badWordsFound": ["idiota"], "censoredText": "Você é um ******" }
```

### OCR + texto — `POST /v1/imagem/ocr` (`/v1/images/ocr`)

Lê o texto dentro da imagem (OCR) e já modera o texto encontrado.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `file` / `url` / `base64` | arquivo / texto | A imagem a analisar. |

```json
{ "isSafe": true, "badWordsFound": [], "extractedText": "texto lido da imagem" }
```

### Moderação de áudio — `POST /v1/audio/moderar` (`/v1/audio/moderate`) — em breve

Transcreve o áudio e modera a transcrição.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `file` / `url` | arquivo / texto | O áudio a analisar. |

```json
{ "isSafe": true, "badWordsFound": [], "transcription": "texto transcrito" }
```

### Classificação da imagem — `POST /v1/imagem/classificar` (`/v1/images/classify`)

Classifica a natureza da imagem: foto real, desenho, anime, arte digital,
render 3D ou gerada por IA.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `file` / `url` / `base64` | arquivo / texto | A imagem a analisar. |
| `confiancaMinima` | número 0–1 | Confiança mínima para considerar a classificação suficiente. |

```json
{ "success": true, "imageType": "realPhoto", "confiancaSuficiente": true }
```

### Estimativa de idade — `POST /v1/rosto/idade` (`/v1/faces/age`)

Estima idade e gênero de cada rosto na imagem. É estimativa visual,
não prova de idade.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `file` / `url` / `base64` | arquivo / texto | A imagem a analisar. |
| `underAgeCheck` | inteiro | Idade de corte: marca `isUnderAge` abaixo dela. Padrão: 18. |

```json
{ "faces": [{ "age": 25, "gender": "male", "isUnderAge": false }] }
```

### Idade em vídeo — `POST /v1/rosto/idade-video` (`/v1/faces/age-video`)

Estima idade em vídeo e conta pessoas únicas ao longo dos quadros.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `file` / `url` | arquivo / texto | O vídeo a analisar. |
| `underAgeCheck` | inteiro | Idade de corte. |
| `frames` | inteiro | Quantos quadros analisar. |

```json
{ "uniquePeopleCount": 2, "faces": [{ "age": 25, "gender": "male" }] }
```

### Cadastro facial — `POST /v1/rosto/cadastrar` (`/v1/faces/enroll`)

Gera o template facial para você guardar no seu banco e comparar depois.
A foto não fica armazenada no servidor: o template volta no JSON e quem
guarda é você.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `file` / `url` / `base64` | arquivo / texto | Foto do rosto. |
| `requireRealPhoto` | booleano | `true` rejeita desenho/anime. Padrão: o da aba Sensibilidade. |

```json
{ "success": true, "template": { "descriptor": [0.012, -0.034, "..."] } }
```

### Comparação facial — `POST /v1/rosto/comparar` (`/v1/faces/compare`)

Compara a foto atual com a foto cadastrada ou com o template salvo.

O fluxo completo é em dois passos: primeiro cadastre com
`/v1/rosto/cadastrar` e guarde o template; depois compare enviando a
foto atual e o template.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `file` / `url` / `base64` | arquivo / texto | Foto atual. |
| `registeredFile` / `registeredUrl` / `registeredBase64` | arquivo / texto | Foto cadastrada. |
| `template` | JSON | Template gerado no cadastro, alternativo à foto cadastrada. |
| `threshold` | número 0–1 | Similaridade mínima para considerar a mesma pessoa. Padrão: 0,65. |
| `requireRealPhoto` | booleano | `true` rejeita desenho/anime. |

```json
{ "isMatch": true, "similarity": 0.91, "threshold": 0.65 }
```

### Utilitários

| Método e rota | Apelido | Descrição |
| --- | --- | --- |
| `GET /v1/saldo` | `/v1/balance` | Saldo e validade do pacote. |
| `GET /v1/uso` | `/v1/usage` | Histórico e resumo de consumo. |
| `GET /v1/saude` | `/v1/health` | Status do serviço (sem autenticação). |

## Exemplo completo em JavaScript

```js
const fs = require('node:fs');

async function moderarImagem(caminho) {
  const base64 = fs.readFileSync(caminho).toString('base64');

  const resposta = await fetch(
    'https://sensive18.caiomultiversando.com.br/v1/imagem/moderar',
    {
      method: 'POST',
      headers: {
        Authorization: 'Bearer s18_live_SUA_CHAVE',
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ base64 })
    }
  );

  const json = await resposta.json();
  if (!json.ok) throw new Error(json.error.message);
  return json.data; // { isSafe, explicitScore, topCategory }
}

moderarImagem('foto.jpg').then(console.log);
```

## Sensibilidade

Na área do cliente, a aba **Sensibilidade** define os padrões da sua
conta para cada função: a partir de qual nível de certeza a análise vira
bloqueio, palavras bloqueadas e permitidas personalizadas, idade de
corte e muito mais. Há perfis prontos — Leve, Equilibrado e Rigoroso.
Sem mexer em nada, a API já funciona com o padrão equilibrado.

Um parâmetro enviado numa requisição (como `threshold`) sobrescreve o
padrão da conta só naquela chamada.

## Erros

Erros sempre voltam em português, com código estável para o seu código
tratar:

| Status | Código | Significado |
| --- | --- | --- |
| 400 | `BAD_REQUEST` | Entrada inválida. |
| 401 | `UNAUTHORIZED` | Chave ausente, inválida ou revogada. |
| 402 | `NO_ACTIVE_PLAN` | Nenhum pacote comprado ainda. |
| 402 | `INSUFFICIENT_REQUESTS` | Saldo insuficiente para a operação. |
| 402 | `PLAN_EXPIRED` | Pacote vencido. |
| 409 | `PLAN_ACTIVE` | Já existe pacote vigente com saldo. |
| 413 | `FILE_TOO_LARGE` | Arquivo maior que o limite permitido. |
| 429 | `RATE_LIMITED` | Muitas requisições em pouco tempo. |
| 503 | `COMING_SOON` | Função ainda em breve. |
| 503 | `MODEL_UNAVAILABLE` | A análise não concluiu; o débito é estornado. |

## Idempotência

Para repetir uma chamada sem debitar duas vezes (por exemplo, após uma
falha de rede), envie o cabeçalho `Idempotency-Key` com um valor único
por operação:

```bash
curl -X POST https://sensive18.caiomultiversando.com.br/v1/imagem/moderar \
  -H "Authorization: Bearer s18_live_SUA_CHAVE" \
  -H "Idempotency-Key: pedido-12345" \
  -F "file=@foto.jpg"
```

Uma repetição com a mesma chave não debita de novo.

## Testar sem código

Na área do cliente você testa cada função pelo navegador, vê o custo e
o saldo restante, e copia o exemplo de código pronto. Cada função também
tem sua página própria no site, com explicação e seção de teste:
https://sensive18.caiomultiversando.com.br/funcoes/moderacao-de-imagem
