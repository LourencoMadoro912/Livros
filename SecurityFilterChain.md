#SecurityFiletChain Spring Securty

O que é:

        O SecurityFilterChain é um bean que define como as requisições HTTP serão filtradas e protegidas.

        Ele substitui a antiga configuração baseada em WebSecurityConfigurerAdapter.

        É nele que configuramos:

        Quais endpoints precisam de autenticação.

        Quais roles podem acessar cada rota.

        Se haverá CSRF, CORS, sessões, etc.

        Onde o filtro JWT entra na cadeia de segurança.
