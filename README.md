# Whats Hoyt — instalador

Aqui ficam **só os instaladores** do aplicativo do Whats Hoyt para computador.
O código da plataforma não está aqui.

## Baixar

**[→ Baixar a versão mais nova](https://github.com/alanmetzler/whats-hoyt-instalador/releases/latest)**

Esse link é sempre o mesmo e sempre aponta para a versão atual.

| Arquivo | Para quem |
| --- | --- |
| `Whats-Hoyt-Setup-X.Y.Z.exe` | Windows |
| `Whats-Hoyt-X.Y.Z-arm64.dmg` | Mac com chip Apple (M1 em diante) |
| `Whats-Hoyt-X.Y.Z.dmg` | Mac com processador Intel |
| `latest.yml`, `latest-mac.yml` | não baixe — é o que o aplicativo lê para se atualizar |

## Instalar só uma vez

Depois da primeira instalação **ninguém reinstala nada**: quando sai versão
nova, o próprio aplicativo avisa na faixa do topo e atualiza sozinho ao clicar.

### Na primeira vez aparece um aviso do sistema

Os instaladores não são assinados com certificado digital — a HOYT não tem um.
Não é vírus, é a ausência do carimbo pago:

- **Windows.** *"O Windows protegeu o computador"* → **Mais informações → Executar assim mesmo.**
  Acontece uma vez por versão. A atualização automática funciona normalmente.
- **Mac.** Abra a primeira vez com **clique direito → Abrir** (dois cliques não
  deixam). No Mac a atualização automática **não** funciona sem assinatura:
  quando sair versão nova, baixe o `.dmg` novo por aqui.

## Por que este repositório existe separado

O aplicativo instalado procura o arquivo de atualização **sem fazer login**.
Em repositório privado essa busca dá 404 para sempre — ou seja, a atualização
automática nunca funcionaria. Por isso os instaladores moram aqui, num
repositório público, e o código continua no privado.

## Como uma versão nova chega aqui

Sozinha. A esteira que monta o `.exe` e o `.dmg` roda no repositório do código
e publica aqui a cada versão nova. Ninguém sobe arquivo à mão.
