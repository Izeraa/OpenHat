# OpenHat

> Primeira base de código importada do Grifo Sandbox. Esta importação é um ponto de partida técnico, não uma dependência permanente nem uma fusão entre os projetos.

OpenHat é um projeto independente. A estrutura abaixo foi copiada para permitir evolução em paralelo; nomes, arquitetura e componentes serão adaptados conforme os objetivos próprios do OpenHat forem definidos.

## Base inicial

A base importada é um runtime Linux em C11 para execução controlada. O código e a documentação mantêm, nesta primeira cópia, os nomes originais do Grifo Sandbox para preservar a integridade técnica da importação.

**Atenção:** a própria documentação de origem declara que o isolamento completo de contêiner ainda não está implementado. Não use esta base para executar código não confiável como se já fosse uma fronteira de segurança completa.

## Proveniência

- Repositório de origem: [Izeraa/GrifoAgente](https://github.com/Izeraa/GrifoAgente)
- Diretório de origem: `GrifoSandbox/`
- Importação inicial: 2026-12-14
- Após esta cópia, OpenHat e Grifo Sandbox seguem desenvolvimento independente.

## Documentação técnica herdada

Consulte `docs/architecture/`, `docs/modules/` e `docs/roadmap/` para conhecer a arquitetura e o estado declarado da base importada.

## Próximos passos

- Definir a arquitetura própria do OpenHat.
- Revisar quais módulos da base serão reaproveitados, adaptados ou substituídos.
- Atualizar nomes, build e documentação somente após decisões explícitas de arquitetura.

---

## Registro técnico original do Grifo Sandbox

**Estado:** runtime C11 em evolução. Core, Process Manager, Resource Manager, Namespace Manager e User Namespace Manager iniciais implementados. O user namespace, o mapeamento UID/GID e a execução foram validados no CI Ubuntu. O PID namespace já possui integração inicial com PID 1 supervisor/reaper, montagem opcional de procfs e testes de integração cuja execução privilegiada depende das permissões do host. O Filesystem Manager valida planos, abre rootfs, resolve/cria diretórios e abre origens bind por descritores; aplica bind/tmpfs e integra uma primeira troca de raiz via `pivot_root`; testes privilegiados e demais camadas de isolamento ainda pendentes. Não há isolamento completo de contêiner.

O Grifo Sandbox é um projeto autocontido de execução controlada para IAs e aplicações. Poderá ser usado pelo Grifo Agent, MuseCpp e projetos independentes.

## Modelo de armazenamento

O Sandbox usará diretórios reais para rootfs, sessões, temporários e volumes persistentes. O SQLite guardará metadados, configurações, estado, pilha LIFO e auditoria; não substituirá o filesystem. Os caminhos serão configuráveis e imagens rootfs grandes não devem ser versionadas no Git. O rootfs será preparado explicitamente, sem downloads ou instalações implícitas.

## Direção técnica

- Runtime principal em C11; Python apenas como ferramenta auxiliar opcional.
- Organização modular inspirada no Cargo, adaptada ao ecossistema C.
- API independente da linguagem do cliente.
- Execução de processos com captura separada de stdout/stderr, timeout e limite de saída.
- Resource Manager para cgroups v2 em hierarquia previamente delegada.
- Namespace Manager para mount, network, IPC e UTS.
- User Namespace Manager com mapeamento UID/GID pelo pai antes de liberar o filho.
- Security Manager inicial opt-in: no_new_privs, remoção de capabilities, seccomp denylist ampliado e allowlist mínimo experimental para ELF dinâmico simples.
- FD Manager inicial: fecha descritores herdados acima de stderr antes de exec, usando close_range com fallback por RLIMIT_NOFILE.
- Filesystem Manager parcial: validação e resolução por descritores; bind mounts read-only por padrão, read-write explícito e tmpfs limitado com rollback inicial. `gs_process_run_with_filesystem()` integra a preparação dos mounts e cwd no filho antes de exec; `pivot_root` e desmontagem da raiz antiga possuem implementação inicial, ainda sem validação privilegiada abrangente.
- SQLite próprio planejado para estado e pilha LIFO.
- Compartilhamento de ambiente entre IAs com permissões e auditoria.

## Estado de implementação

A implementação permanece parcial. A documentação técnica herdada detalha o que está implementado, o que ainda depende de testes privilegiados e o que continua no roadmap. A cópia não representa uma certificação de segurança nem validação de funcionamento no ambiente-alvo.
