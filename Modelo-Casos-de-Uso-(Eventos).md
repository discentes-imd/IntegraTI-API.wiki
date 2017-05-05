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
        4. [Registrar arquivo (CSU 04)](#registrar-arquivo-csu-04)
        5. [Registrar participação em evento (CSU 05)](#registrar-participação-em-evento-csu-05)
        6. [Notificar usuário (CSU 06)](#notificar-usuário-csu-06)
        7. [Enviar email (CSU 07)](#enviar-email-csu-07)
        8. [Registrar área de interesse (CSU 08)](#registrar-área-de-interesse-csu-08)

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
| Exemplo de regra 2 (RN02)  | O arquivo enviado para o sistema deve ter a extensão '.pdf'  |

### Casos de Uso
#### Realizar login (CSU 01)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | Usuário loga no IntegraTI com sua conta |
| Ator Primário | Usuário |
| Pré-condições  | Usuário não estar logado no sistema e ter um login no sigaa  |
| Fluxo Principal  | <ol><li>Usuário seleciona opção "Entrar"</li><li>Usuário insere suas dados de login do sigaa</li><li>Sistema inicia caso de uso</li><li>Sistema cria sessão para o usuário</li></ol> |
| Pós-condições  | bla  |
| Regras de Negócio | bla |

#### Autenticar usuario pela API do sigaa (CSU 02)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | bla |
| Ator Primário | bla |
| Pré-condições  | bla  |
| Fluxo Principal  | bla  |
| Pós-condições  | bla  |
| Regras de Negócio | bla |

#### Registrar evento (CSU 03)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | bla |
| Ator Primário | bla |
| Pré-condições  | bla  |
| Fluxo Principal  | bla  |
| Pós-condições  | bla  |
| Regras de Negócio | bla |

#### Registrar arquivo (CSU 04)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | bla |
| Ator Primário | bla |
| Pré-condições  | bla  |
| Fluxo Principal  | bla  |
| Pós-condições  | bla  |
| Regras de Negócio | bla |

#### Registrar participação em evento (CSU 05)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | bla |
| Ator Primário | bla |
| Pré-condições  | bla  |
| Fluxo Principal  | bla  |
| Pós-condições  | bla  |
| Regras de Negócio | bla |

#### Notificar usuário (CSU 06)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | bla |
| Ator Primário | bla |
| Pré-condições  | bla  |
| Fluxo Principal  | bla  |
| Pós-condições  | bla  |
| Regras de Negócio | bla |

#### Enviar email (CSU 07)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | bla |
| Ator Primário | bla |
| Pré-condições  | bla  |
| Fluxo Principal  | bla  |
| Pós-condições  | bla  |
| Regras de Negócio | bla |

#### Registrar área de interesse (CSU 08)
| Tópico | Descrição|
| -----: | -------- |
| Sumário  | bla |
| Ator Primário | bla |
| Pré-condições  | bla  |
| Fluxo Principal  | bla  |
| Pós-condições  | bla  |
| Regras de Negócio | bla |