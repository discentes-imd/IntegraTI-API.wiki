# Sumário
1. [Introdução](#introdução)
2. [Modelo Casos de Uso](#modelo-casos-de-uso)
    - [Diagrama de Casos de Uso](#diagrama-de-casos-de-uso)
    - [Descrição de Atores](#descrição-de-atores)
    - [Regras de Negócio](#regras-de-negócio)
    - [Casos de Uso](#casos-de-uso)
        1. [Realizar login (CSU 01)](#realizar-login-csu-01)
        2. [Autenticar usuário pela API do sigaa (CSU 02)](#autenticar-usuario-pela-api-do-sigaa-csu-02)
        3. [Registrar evento (CSU 03)](#registrar-evento-csu-03)
        4. [Adicionar arquivo (CSU 04)](#adicionar-arquivo-csu-04)
        5. [Registrar arquivo (CSU 05)](#registrar-arquivo-csu-05)
        6. [Adicionar tag (CSU 06)](#adicionar-tag-csu-06)
        7. [Registrar tag (CSU 07)](#registrar-tag-csu-07)
        8. [Editar perfil (CSU 08)](#editar-perfil-csu-08)
        9. [Registrar participação em evento (CSU 09)](#registrar-participação-em-evento-csu-09)
        10. [Notificar usuário (CSU 10)](#notificar-usuário-csu-10)
        11. [Enviar email (CSU 11)](#enviar-email-csu-11)
        12. [Registrar área de interesse (CSU 12)](#registrar-área-de-interesse-csu-12)

# Introdução
Documento referente ao modelo casos de uso do módulo de eventos do software IntegraTI desenvolvido pela equipe DevBTI.

# Modelo Casos de Uso

## Diagrama de Casos de Uso
![Diagrama de Casos de Uso](https://github.com/bti-imd/IntegraTI-API/blob/master/Documents/Evento%20Casos%20de%20uso.png)

## Descrição de Atores
| Ator  | Descrição |
| ----: | --------- |
| Usuário  | Usuário do sistema, podendo ser um docente ou discente  |
| Tempo  | Cronometro no sistema configurável para dias ou horas antes do evento  |

## Regras de Negócio
| Regra  | Descrição |
| -----: | --------- |
| Exemplo de regra (RN01)  | Usuário deve estar logado para criar evento  |
| Arquivos em formato pdf (RN02)  | O arquivo enviado para o sistema deve ter a extensão '.pdf'  |

### Casos de Uso
#### Realizar login (CSU 01)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | Usuário loga no IntegraTI com sua conta |
| Ator Primário | Usuário |
| Pré-condições  | Usuário não estar logado no sistema e ter um login no sigaa  |
| Fluxo Principal  | <ol><li>Usuário seleciona opção "Entrar"</li><li>Usuário insere suas dados de login do sigaa</li><li>Sistema inicia caso de uso [Autenticar usuário pela API do sigaa (CSU 02)](#autenticar-usuario-pela-api-do-sigaa-csu-02)</li><li>Sistema cria sessão para o usuário</li></ol> |
| Pós-condições  | Usuário estar logado no sistema  |
| Regras de Negócio | NA |

#### Autenticar usuario pela API do sigaa (CSU 02)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | Sistema autentica dados do usuário com a API do Sigaa |
| Ator Primário | Sistema |
| Pré-condições  | NA  |
| Fluxo Principal  | <ol><li>Sistema acessa a API do Sigaa</li><li> Sistema compara as informações recebidas do usuário com as informações do Sigaa</li><li>Sistema retorna uma autorização de login</li></ol>  |
| Fluxo Alternativo 2. (usuário inválido no Sigaa)  |  <ol><li>Sistema retorna mensagem informando usuário inválido e bloqueando o login</li></ol> |
| Pós-condições  | Usuário estar válidado pelo sistema e elegível para fazer login  |
| Regras de Negócio | NA |

#### Registrar evento (CSU 03)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | Usuário registra evento no sistema |
| Ator Primário | Usuário |
| Pré-condições  | Usuário estar logado no sistema  |
| Fluxo Principal  | <ol><li>Usuário preenche as informações do evento</li><li>Usuário anexa o arquivo do evento</li><li>Sistema cadastra evento</li><li>Sistema inicia caso de uso [Registrar arquivo (CSU 04)](#registrar-arquivo-csu-04) passando as informações do evento criado</li></ol>  |
| Pós-condições  | Evento estar cadastrado no sistema  |
| Regras de Negócio | NA |

#### Adicionar arquivo (CSU 04)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | Sistema registra arquivo fornecido a um evento passado |
| Ator Primário | Sistema |
| Pré-condições  | Ter um evento recém registrado  |
| Fluxo Principal  | <ol><li>Sistema verifica se o arquivo segue a [regra de negócio RN02](#regras-de-negócio)</li><li>Sistema registra o arquivo para o evento passado</li></ol>  |
| Fluxo Alternativo 1 (arquivo não é pdf) | <ol><li>Sistema informa erro e retorna ao formulário do evento</li></ol> |
| Pós-condições  | O arquivo ter sido registrado pra o evento passado  |
| Regras de Negócio | RN02 |

#### Registrar arquivo (CSU 05)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | Sistema registra arquivo fornecido a um evento passado |
| Ator Primário | Sistema |
| Pré-condições  | Ter um evento recém registrado  |
| Fluxo Principal  | <ol><li>Sistema verifica se o arquivo segue a [regra de negócio RN02](#regras-de-negócio)</li><li>Sistema registra o arquivo para o evento passado</li></ol>  |
| Fluxo Alternativo 1 (arquivo não é pdf) | <ol><li>Sistema informa erro e retorna ao formulário do evento</li></ol> |
| Pós-condições  | O arquivo ter sido registrado pra o evento passado  |
| Regras de Negócio | RN02 |

#### Adicionar tag (CSU 06)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | bla |
| Ator Primário | bla |
| Pré-condições  | bla  |
| Fluxo Principal  | <ol><li></li></ol>  |
| Pós-condições  | bla  |
| Regras de Negócio | NA |

#### Registrar tag (CSU 07)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | bla |
| Ator Primário | bla |
| Pré-condições  | bla  |
| Fluxo Principal  | <ol><li></li></ol>  |
| Pós-condições  | bla  |
| Regras de Negócio | NA |

#### Editar perfil (CSU 08)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | bla |
| Ator Primário | bla |
| Pré-condições  | bla  |
| Fluxo Principal  | <ol><li></li></ol>  |
| Pós-condições  | bla  |
| Regras de Negócio | NA |

#### Registrar participação em evento (CSU 09)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | bla |
| Ator Primário | bla |
| Pré-condições  | bla  |
| Fluxo Principal  | <ol><li></li></ol>  |
| Pós-condições  | bla  |
| Regras de Negócio | NA |

#### Notificar usuário (CSU 10)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | bla |
| Ator Primário | bla |
| Pré-condições  | bla  |
| Fluxo Principal  | <ol><li></li></ol>  |
| Pós-condições  | bla  |
| Regras de Negócio | NA |

#### Enviar email (CSU 11)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | bla |
| Ator Primário | bla |
| Pré-condições  | bla  |
| Fluxo Principal  | <ol><li></li></ol>  |
| Pós-condições  | bla  |
| Regras de Negócio | NA |

#### Registrar área de interesse (CSU 12)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | Usuário registra interesse em um tipo de evento ou em uma tag de eventos  |
| Ator Primário | Usuário |
| Pré-condições  | Usuário estar logado no sistema  |
| Fluxo Principal  | <ol><li></li></ol>  |
| Pós-condições  | Área de interesse ter sido registrada para o usuário  |
| Regras de Negócio | NA |