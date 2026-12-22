# Plano de execução e diário do projeto

## Retomada em 22/12/2026

- [x] W00 · Base v0.1 preservada e planejamento registrado.
- [ ] W01 · Próxima tarefa. Executar a demonstração conforme README em perfil novo, documentar comportamento a 360, 768 e 1440 px e iniciar a v0.2 em app/. Ainda não houve aceite funcional da versão navegável.
- [ ] W02 a W10 · Planejadas conforme tabela abaixo. Atualizar este quadro e a linha da etapa ao concluir.

**Teste inicial reproduzível.** Verificar os seis materiais e saldo 140 de Papel A4. Tentar saída 141 e confirmar que nada foi gravado. Registrar entrada 10 e saída 3. Conferir 147 na lista e no histórico, recarregar, consultar auditoria e trocar o nome em Configurações. Testar foco, teclado, menu móvel, busca, tema e cancelamento de formulário. Usar perfil descartável para não interferir em testes anteriores.

### O que existe

A referência visual aceita tem fundo azul profundo, cartões grafite, ação azul, entradas verdes, saídas corais e alertas âmbar. Preservar ícones lineares, transições discretas, temas claro e escuro, menu lateral no computador e navegação móvel. A prévia conceitual tinha mais opções que o protótipo.

A demonstração traz painel, consulta de materiais, entradas, saídas, histórico, auditoria simulada e configuração do nome. Os gráficos misturam séries de exemplo com totais locais. Os contadores de hoje acumulam movimentos de outras datas. O relógio é do cliente e os dados podem ser apagados. Não existem login real, usuários gerenciáveis, banco central, estornos ou relatórios completos.

## Cronograma estimado

Semanas relativas ao início do desenvolvimento, com cinco dias úteis por semana e uma pessoa em dedicação integral. Estimativa inicial de 12 semanas (60 dias úteis), sujeita à disponibilidade, validação das regras e infraestrutura. Cada etapa usa a entrega anterior. Reestimar ao encerrar W01 e W04. As versões mantêm a sequência funcional planejada, com validação de segurança antes da operação real.

| Etapa | Semana | Trabalho em ordem | Evidência para concluir |
|---|---|---|---|
| W01 · v0.1.1 | 1 | D1–2 testar base e registrar falhas. D3 separar interface, armazenamento e regras. D4–5 corrigir datas, gráfico e navegação. Documentar modelo de dados. | Roteiro inicial passa nas três larguras. Virada do dia preserva histórico e reinicia totais. Registrar capturas com dados fictícios e testes. |
| W02 · v0.2 | 2 | D1 definir código estável, nome, descrição, unidade, categoria, local e mínimo. D2–3 criar, editar, buscar. D4 arquivar e reativar. D5 testar. | Código duplicado recusado. Cadastro começa zerado. Arquivado some das novas operações e continua consultável. Mudança de nome preserva descrição histórica. |
| W03 · v0.3 | 3 | D1 definir protocolo, origem, destino, recebedor, motivo e documento. D2–3 implementar confirmação com saldo antes/depois. D4 filtros. D5 testes locais. | Entrada 20 e saída 8 resultam em 12. Impedir zero, negativos, duplo clique e retirada acima do disponível. Cancelar não grava. |
| W04 · v0.4 | 4–5 | S4 preparar ambiente reproduzível, PostgreSQL, migrações, dados de teste e API. S5 implementar transações, autenticação, sessões, relógio do servidor e integração. | Instalação limpa e reinício conservam dados. Dois navegadores veem o mesmo saldo. Duas saídas de 7 contra 10 geram uma confirmação e saldo 3. Repetir a mesma requisição não duplica. |
| W05 · v0.5 | 6 | D1 validar matriz. D2–3 cadastrar, editar e desativar contas. D4 aplicar escopo e revogar sessões. D5 testar API diretamente. | Testes de permissão positiva e negativa por perfil. Conta desativada perde acesso e mantém autoria. Impedir remoção do último administrador ativo. |
| W06 · v0.6 | 7 | D1 restringir privilégios do banco. D2–3 estorno vinculado e justificativa. D4 trilha de ações e consulta. D5 testes de integridade. | Reproduzir exemplo de estorno abaixo. Bloquear segundo estorno, edição, DELETE e TRUNCATE pela conta da aplicação. Falha de auditoria reverte a operação. |
| W07 · v0.7 | 8 | D1 abrir inventário com corte temporal. D2 contagem cega. D3 reconciliar lançamentos durante contagem. D4 aprovar diferenças. D5 testar fechamento. | Esperado 20 e contado 18 gera divergência −2. Só ajustar após autorização, uma vez, com justificativa e referência ao inventário. |
| W08 · v0.8 | 9 | D1–2 consultar saldo por data, extrato, consumo, mínimos e estornos. D3 filtros por período, material, operador, setor e destino. D4–5 CSV, Excel, PDF e impressão. | Totais exportados reconciliados com o extrato. Validar acentos, fuso, filtros, acesso e registro de exportações. |
| W09 · v0.9 | 10–11 | S10 testes ponta a ponta, carga, concorrência, acessibilidade, sessões, proteção de credenciais e dependências. S11 automatizar backup, cópia externa protegida, monitoramento e restauração isolada. | Registrar tempos reais de recuperação e perda potencial. Comparar saldos e trilha após restauração. Testar retenção em ambiente de teste. Resolver falhas críticas. |
| W10 · v1.0 | 12 | D1 homologar com operadores e auditor. D2 validar domínio, ambiente e reversão. D3 preparar carga inicial conferida e manual. D4 publicar após autorização. D5 monitorar e reconciliar. | Aceite registrado, cópia recuperável, HTTPS e acesso verificados, saldos iniciais aprovados, roteiro de reversão testado e versão marcada no Git. |

## Regras que orientam a implementação

- Prioridades do usuário — sistema responsivo, banco persistente, cadastro, edição e exclusão de materiais e usuários, níveis de privilégio e histórico permanente para conferência. Nome provisório configurável. Exclusão operacional por arquivamento ou desativação.
- Modelo proposto — usuários, perfis, permissões, materiais, categorias, locais, saldos por material/local, movimentos, eventos de auditoria, inventários e contagens. Destinatário pode ser distinto do operador. Usar identificadores estáveis e preservar os dados relevantes na data do fato.
- Registrar movimento, saldo e auditoria na mesma transação, com validação de quantidade, bloqueio concorrente e chave única de requisição. Guardar protocolo, instante UTC, autor autenticado, local, quantidade, unidade, motivo, referência e saldos. Definir fuso de exibição com a instituição.
- Correção por novo evento. Entrada +200, saída incorreta −100, estorno +100 vinculado à saída, nova saída −10. Resultado 190 com quatro registros. Não reescrever o original. Prever decisão para estorno de entrada já consumida.
- Auditar acessos, recusas, alterações com antes/depois, privilégios, exportações, inativações e estornos. Nunca gravar senhas ou tokens. Separar conta de migração e conta operacional. Administrador da aplicação também não apaga histórico. Para riscos de administração direta do servidor, avaliar encadeamento de hashes, cópia independente com retenção bloqueada e verificação periódica. Backup comum sozinho não garante imutabilidade.

### Perfis propostos para validação em W05

| Perfil | Acesso inicial |
|---|---|
| Consulta | Ver saldos no escopo concedido |
| Operador | Consultar, cadastrar materiais, lançar entradas e saídas e solicitar estorno |
| Gestor | Operar, editar e arquivar materiais, aprovar estornos e ajustes, consultar histórico e exportar |
| Auditor | Consultar histórico, estoque e auditoria, exportar sem modificar registros |
| Administrador | Gerenciar contas, perfis e configuração, acessar funções operacionais e auditoria |

Proposta de separação de funções — impedir aprovação da própria solicitação. Confirmar exceções e restrições por unidade antes de codificar.

### Decisões em aberto

| Quando | Perguntas ao responsável | Impacto |
|---|---|---|
| W01–02 | Instituição, materiais de consumo ou permanentes, unidades fracionárias, lotes, validade, série, locais e valores? | Campos, precisão e rastreabilidade |
| W03 | Quem recebe, matrícula, setor, necessidade de devolução, cautela, assinatura, transferência ou autorização prévia? | Fluxos e vínculos |
| W04–05 | Quantos usuários simultâneos, rede interna ou internet, fuso, perfis e aprovação independente? | Autenticação, escopo e carga |
| W09–10 | Prazo de retenção, responsáveis externos, tolerância à perda e indisponibilidade, orçamento e ambiente permitido? | Recuperação e implantação |

Opção técnica em avaliação — Next.js, TypeScript, Tailwind, shadcn/ui, Lucide ou Tabler, Motion, Recharts, Prisma e PostgreSQL. Reavaliar componentes open source antes de adicionar dependências. Verificar licenças e compatibilidade ARM64. Considerar Oracle Cloud, Docker Swarm, Traefik e Cloudflare com banco, credenciais e serviços isolados. Confirmar infraestrutura antes de qualquer mudança. A stack proposta ainda não está instalada neste repositório.

Backlog condicional — etiquetas e QR Code, leitor pela câmera, importação Excel, fotos, anexos, alertas, solicitações internas, notificações, patrimônio, PWA e modo offline. Se alguma função for essencial para a operação, revisar o cronograma e registrar a decisão.

## Diário

22/12/2026 | W00 | README.md, AGENTS.md, demo/index.html e este plano | Fonte v0.1 recuperada e perfil anonimizado. Sintaxe JavaScript verificada. Sem teste funcional em navegador nesta entrega. Próximo passo W01, teste inicial acima.
