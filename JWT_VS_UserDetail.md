# JWT vs UserDetais 

O papel de cada um:

JWT:

          É o token que carrega informações do usuário (ID, email, roles).

          Serve para autenticar requisições sem precisar consultar o banco a cada vez.

          É stateless: o servidor não guarda sessão, apenas valida o token.

UserDetails:

           É a interface padrão do Spring Security para representar o usuário autenticado.

           Define login (getUsername()), senha (getPassword()), e permissões (getAuthorities()).

           Permite que o Spring aplique regras de segurança (roles, bloqueio de conta, expiração).


Por que usar juntos:
Integração com Spring Security

           O Spring não entende diretamente o JWT.

           Ele precisa de um objeto UserDetails para saber quem está logado e quais permissões aplicar.

           O JWT fornece os dados → o UserDetails adapta esses dados para o Spring.

Autorização baseada em roles:

           O JWT pode carregar claims como "role": "ADMIN".

           O UserDetails transforma isso em GrantedAuthority("ROLE_ADMIN").

           Assim, o Spring consegue proteger endpoints com @PreAuthorize("hasRole('ADMIN')").

Validação de conta:

           O JWT só diz “esse usuário existe”.

           O UserDetails permite verificar se a conta está ativa, bloqueada ou expirada.
 
           Isso evita que tokens válidos sejam usados por contas desativadas.

Consistência:

           O JWT é ótimo para autenticação stateless.

           O UserDetails é o padrão do Spring para autorização.

           Juntos, eles garantem que login e permissões funcionem de forma integrada.

Fluxo prático:
           Usuário faz login → servidor gera JWT com ID + roles.

           Cliente envia JWT em cada requisição.

Filtro JWT no backend:

           Valida token.

           Extrai claims (ID, email, role).

           Cria um objeto UserDetails com essas informações.

Injeta no contexto de segurança do Spring.

           Spring Security usa UserDetails para aplicar regras de autorização.

Resumindo
           O JWT é o “cartão de acesso” do usuário.

           O UserDetails é a forma como o Spring Security entende esse cartão.

Trabalhar com os dois juntos garante que:

           O token seja validado.

           O usuário seja reconhecido.

           As permissões sejam aplicadas corretamente.
