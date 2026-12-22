# Gestão de materiais | StockFlow (nome provisório)

Sistema web responsivo em português para registrar entradas e saídas, conferir saldos e preservar a autoria e o histórico para auditoria. O nome do repositório não define a instituição nem o nome final do produto.

**Comece por [AGENTS.md](AGENTS.md)** e consulte o [cronograma e estado atual](docs/CRONOGRAMA.md). Para retomar em outro PC, peça ao agente «Acesse serjaoberrantero1986/escape-from-prision-system, leia AGENTS.md e continue a próxima tarefa pendente».

## Executar a demonstração

```sh
git clone https://github.com/serjaoberrantero1986/escape-from-prision-system.git
cd escape-from-prision-system
python -m http.server 8080 --bind 127.0.0.1 --directory demo
```

No Windows, se necessário, use `py` no lugar de `python`. Abra http://127.0.0.1:8080 em navegador moderno. Em cópia existente, confira `git status` e sincronize a main limpa com `git pull --ff-only`.

A v0.1 é HTML, CSS e JavaScript em [demo/index.html](demo/index.html). Use dados fictícios. O localStorage stockDemo pertence ao navegador e à origem. Clonar o repositório leva o código e a documentação, sem os lançamentos locais. O usuário exibido é simulado. A demonstração não oferece proteção de auditoria nem acesso multiusuário.

A publicação privada original é independente deste GitHub. O código foi trazido da revisão 1f0b3d8c3ee53f4414a0537d8faba5d68a3fbe33 com identificação pessoal substituída. Nenhum deploy é necessário para testar.
