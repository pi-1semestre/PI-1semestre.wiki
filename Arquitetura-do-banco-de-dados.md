# 1. Visão Geral
O sistema foi projetado para gerenciar o cadastro de animais, vinculando-os a características específicas (espécie, pelagem, porte, sexo) e aos responsáveis (administradores). Além disso, o sistema prevê o gerenciamento de voluntários da ONG e mensagens de contato/feedback.

# 2. Modelos de Dados

## 2.1 Modelo Conceitual
O modelo de alto nível identifica as entidades principais e seus relacionamentos:
- **Entidades Fortes:** Animais, Administradores, Voluntários, Mensagem.
- **Entidades de Domínio (Atributos):** Pelagem, Espécies, Porte, Sexo (utilizadas para normalização).
- **Relacionamentos:** - Um Animal **pertence** a uma Espécie, Pelagem, Porte e Sexo (1:N).
    - Um Administrador **gerencia** N Animais.
    - Voluntários e Mensagens possuem vínculos com registros de e-mail para comunicação.

<img width="1024" height="947" alt="PI1sem drawio (1)" src="https://github.com/user-attachments/assets/e1190c9d-ab6e-4051-99b2-e4a80db1b805" />

____

## 2.2 Modelo Lógico
Nesta etapa, definem-se os tipos de dados e chaves:
- **Chaves Primárias (PK):** Identificadas pelo prefixo `#` (ex: `#idAnimal`).
- **Tipos de Dados:** Uso de `long` para IDs, `varchar` para textos, `int` para idades e `boolean` para o status de disponibilidade.
- **Normalização:** Observa-se que características como "Espécie" e "Pelagem" foram isoladas em tabelas próprias para evitar redundância.

<img width="782" height="952" alt="PI-1SEMESTRE-logico drawio (1)" src="https://github.com/user-attachments/assets/a327cd06-6445-4195-befe-dd61d9a3145f" />
____



## 2.3 Modelo Físico
A implementação técnica (esquema SQL):
- **Nomenclatura:** Tabelas seguem o padrão `tb_` (ex: `tb_animal`).
- **Chaves Estrangeiras (FK):** A tabela `tb_animal` centraliza as FKs, herdando IDs de todas as tabelas de suporte e da tabela de administradores.
- **Integridade Referencial:** Relacionamentos 1:N bem definidos para garantir que um animal não exista sem uma espécie ou um administrador responsável.

<img width="1211" height="656" alt="Captura de tela 2026-06-11 122453" src="https://github.com/user-attachments/assets/4a0d1782-ff93-46fe-8061-5d5fff4459c5" />
>

____

# 3. Dicionário de Tabelas Principais

## tb_animal
Armazena as informações centrais dos pets.
- `idAnimal` (INT, PK): Identificador único.
- `nomeAnimal` (VARCHAR): Nome do pet.
- `idade` (VARCHAR): Idade (nota-se divergência entre o modelo lógico como `int` e físico como `varchar`).
- `disponivel` (BOOLEAN): Status para adoção.
- **Relacionamentos (FKs):** `tb_especie`, `tb_porte`, `tb_pelagem`, `tb_genero`, `tb_administrador`.

## tb_administrador
Usuários com permissões de gestão.
- `idAdministrador` (INT, PK)
- `emailAdm` (VARCHAR)
- `senha` (VARCHAR): Armazenamento de credenciais.

## tb_mensagens / tb_emailMessage...
Sistema de logs para comunicações.
- Vincula o conteúdo da mensagem a um e-mail de origem, garantindo rastreabilidade dos contatos externos.

## tb_voluntarios
Cadastro de colaboradores do projeto.
- Armazena dados básicos como nome e idade, vinculado a uma tabela de e-mails específica.

# 4. Análise da Arquitetura

1. **Normalização:** A arquitetura está na 3ª Forma Normal (3FN), pois atributos multidimensionais (como porte e espécie) foram movidos para tabelas separadas, facilitando a manutenção e futuras consultas/filtros.
2. **Escalabilidade:** O modelo permite adicionar novas espécies ou tipos de pelagem sem alterar a estrutura da tabela principal de animais.
3. **Segurança:** A separação de administradores e voluntários em tabelas distintas permite uma gestão de permissões (ACL) mais clara no desenvolvimento do software.