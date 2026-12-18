# AshOS TV · interface web do PulseTV

Esta versão mantém a página de apresentação na raiz e o player em [app/](app/). O nome PulseTV aparece nos títulos das duas páginas. Consulte também a [documentação técnica](DOCUMENTACAO.md) e a [licença](LICENSE-PROPRIETARY.txt).

## No terminal

Na raiz do repositório, execute os comandos abaixo.

```sh
# Python 3 · Ctrl+C encerra o servidor
python -m http.server 8000 --bind 127.0.0.1 --directory "."
```

## Notas de desenvolvimento

Abra [a página local](http://127.0.0.1:8000/app/index.html). A página carrega `bytepass.js`, `feeds_bundle.js`, `catalog_seed.js` e `app.js` em sequência. Se o catálogo estiver vazio, verifique primeiro os caminhos dos scripts na aba Rede. Use somente conteúdo autorizado para testar reprodução.

O servidor local entrega arquivos estáticos. Serviços externos e autenticação podem exigir configuração adicional. Para pacotes publicados, veja [PulseTV](https://github.com/zackdartdev/pulsetv/releases).
