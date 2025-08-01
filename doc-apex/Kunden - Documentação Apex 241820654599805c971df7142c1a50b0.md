# Kunden - Documentação Apex

## Telas de login

- Padrão do Apex
    - Authentication Scheme
        - LOGIN_AUTENTICACAO
            
            ```sql
            FUNCTION LOGIN_AUTENTICACAO(P_USERNAME IN VARCHAR2,
                                        P_PASSWORD IN VARCHAR2) RETURN BOOLEAN IS
              --
              CURSOR C_USUARIO IS
                SELECT 'S' EXISTE
                  FROM USUARIO_ATM
                 WHERE NOME = P_USERNAME
                   AND SENHA = P_PASSWORD
                   AND PERFIL = 'W';
              --
              V_USUARIO C_USUARIO%ROWTYPE;
              --
              CURSOR C_EMPRESA_ACESSO IS 
                SELECT DISTINCT
                       U.SUPER,
                       E1.ORGANIZACAO_CODIGO,
                       E1.EMPRESA_CODIGO,
                       E1.CODIGO UNI_NEGOCIO_CODIGO,
                       DECODE((DECODE(AG.ORGANIZACAO_CODIGO,
                                         NULL,DECODE(AG.EMPRESA_CODIGO,
                                                     NULL,3,2),1)),'1','O','2','E','N') NIVEL_ACESSO
                  FROM UNIDADE_NEGOCIO_V E1,
                       ACESSO_GRUPO_ATM AG,
                       USUARIO_GRUPO_ATM GU,
                       USUARIO_ATM U
                 WHERE U.NOME = P_USERNAME
                   AND GU.USUARIO_NOME = U.NOME
                   AND AG.GRUPO_SIGLA = GU.GRUPO_SIGLA
                   AND E1.EMPRESA_CODIGO = AG.EMPRESA_CODIGO;
              --                    
              V_EMPRESA_ACESSO  C_EMPRESA_ACESSO%ROWTYPE;  
              --
            BEGIN
              --
              OPEN C_USUARIO;
              FETCH C_USUARIO INTO V_USUARIO;
              IF C_USUARIO%FOUND THEN
                --
                -- Seta as variaveis globais que determinam o acesso do usuário
                OPEN C_EMPRESA_ACESSO;
                FETCH C_EMPRESA_ACESSO INTO V_EMPRESA_ACESSO;
                CLOSE C_EMPRESA_ACESSO;
                --
                :GLB_USUARIO_SUPER      := V_EMPRESA_ACESSO.SUPER;
                :GLB_ORGANIZACAO_CODIGO := V_EMPRESA_ACESSO.ORGANIZACAO_CODIGO;
                :GLB_EMPRESA_CODIGO     := V_EMPRESA_ACESSO.EMPRESA_CODIGO;
                :GLB_UNI_NEGOCIO_CODIGO := V_EMPRESA_ACESSO.UNI_NEGOCIO_CODIGO;
                --
                RETURN TRUE;
                --
              ELSE
                --
                RETURN FALSE;
                --
              END IF;
              CLOSE C_USUARIO;
              --
            END;
            ```
            
- Kunden Login
    - Página 0 - Global
        
        ```jsx
        $("#nav-bar-user .t-Button-label").html("");
        
        const token = sessionStorage.getItem("token"); // fica salvo no sessionStore, não consegue abrir outras abas
        //const token = localStorage.getItem("token"); // fica salvo no localStore, é possivel abrir mais abas da mesma aplicação
        
        function redirecionaPageLogin() {
          if ("&APP_PAGE_ID." != "9999") {
            sessionStorage.removeItem("token");
            //localStorage.removeItem("token");
            window.open("f?p=&APP_ID.:9999:&APP_SESSION.:::1", "_self");
          }
        }
        
        function buscaUsuario(token, loader) {
          apex.server.process(
            "BUSCA_USUARIO",
            {
              x01: token,
            },
            {
              success: (pData) => {
                try {
                  const retorno = JSON.parse(pData);
        
                  if (retorno.success) {
                    const usuario = "&APP_USER.";
        
                    sessionStorage.setItem("token", token);
                    //localStorage.setItem("token", token);
        
                    $("#nav-bar-user .t-Button-label").html(retorno.user);
        
                    if (!usuario) {
                      buscaUsuario(token, loader);
                    } else if (usuario === "nobody") {
                      location.reload();
                    } else {
                      loader.remove();
                    }
                  } else {
                    redirecionaPageLogin();
                  }
                } catch (e) {
                  redirecionaPageLogin();
                }
              },
              dataType: "TEXT",
              error: (err) => {
                loader.remove();
              },
            }
          );
        }
        
        if (token && "&APP_PAGE_ID." != "9999") {
          const loader = apex.widget.waitPopup();
        
          apex.server.process(
            "BUSCA_HOST",
            {},
            {
              success: (pData) => {
                try {
                  const retorno = JSON.parse(pData);
        
                  if (retorno.success) {
                    const request = new XMLHttpRequest();
                    const requestUrl = retorno.hostLogin + "/token";
        
                    request.open("GET", requestUrl);
                    request.setRequestHeader("app-id", "42208");
                    request.setRequestHeader("token", token);
        
                    request.onload = () => {
                      if (request.readyState === request.DONE) {
                        if (request.status === 200) {
                          buscaUsuario(request.responseText, loader);
                        } else {
                          redirecionaPageLogin();
                        }
                      }
                    };
        
                    request.send();
                  } else {
                    redirecionaPageLogin();
                  }
                } catch (e) {
                  redirecionaPageLogin();
                }
              },
              dataType: "TEXT",
              error: (err) => {
                loader.remove();
              },
            }
          );
        } else {
          redirecionaPageLogin();
        }
        
        ```
        
    - Página 9999 - Login
        
        ```jsx
        const request = new XMLHttpRequest();
        const hostLogin = apex.item("P9999_HOST_LOGIN").getValue();
        const redirectUri = apex.item("P9999_REDIRECT_URI").getValue();
        
        const requestUrl = hostLogin + "/login";
        
        request.open("GET", requestUrl);
        request.setRequestHeader("app-id", "43072");
        request.setRequestHeader("redirect-uri", redirectUri);
        request.setRequestHeader("token-storage", "sessionStorage");
        //request.setRequestHeader("token-storage", "localStorage");
        
        request.onload = () => {
          if (request.readyState === request.DONE) {
            if (request.status === 200) {
              $("#tela-login").html(request.responseText);
            }
          }
        };
        
        request.send();
        ```
        
        - Tela
            - Imagem
                
                ![image.png](image.png)
                
            
            ```jsx
            HTP.P('<div id="tela-login"></div>');
            ```
            
        - Campos
            - P9999_REDIRECT_URI
                - Imagem
                    
                    ![image.png](image%201.png)
                    
                - Default → PL/SQL Function Body
                
                ```sql
                	RETURN APEX_UTIL.PREPARE_URL(P_URL => 'f?p='||V('APP_ID')||':10');
                	-- 10 é a página de ínicio
                ```
                
            - P9999_HOST_LOGIN
                - Imagem
                    
                    ![image.png](image%202.png)
                    
                - Default → PL/SQL Function Body
                
                ```sql
                DECLARE
                  --
                  V_HOST_KND_LOGIN VARCHAR2(250) := NULL;
                  --
                BEGIN
                  --
                  ATRIBUTO_PARAMETRO_P(50256,
                                       NULL,
                                       NULL,
                                       NULL,
                                       V_HOST_KND_LOGIN);
                  --
                  RETURN V_HOST_KND_LOGIN;
                  --
                END;
                ```
                
        
    - Navigation Bar
        
        ![image.png](image%203.png)
        
        - Código (URL Target)
            
            ```jsx
            javascript:sessionStorage.removeItem('token'); window.open('f?p=&APP_ID.:9999:&APP_SESSION.:::1', '_self');
            //javascript:localStorage.removeItem('token'); window.open('f?p=&APP_ID.:9999:&APP_SESSION.:::1', '_self');
            ```
            

## Application Items

Crie os seguintes itens globais necessários na aplicação

- GLB_ORGANIZACAO_CODIGO
- GLB_UNI_NEGOCIO_CODIGO
- GLB_EMPRESA_CODIGO
- GLB_USUARIO_SUPER

## Processo

- JavaScript
    
    ```jsx
    function buscaUsuario() {
        const loader = apex.widget.waitPopup();
        
        /*
        
        // Esta sintaxe pode ser utilizada para recuperar o nome de todos os itens da página e adicionar na pageItems
        
        const pageItems = [];
        
    	  apex.page.forEachPageItem(
    	      $("#wwvFlowForm"),
    	      function (el, name) {
    	          if ($v(name))
    	            pageItems.push(`#${name}`);
    	      },
    	      true
    	  );
    	  
        */
        
        const pageItems = [
            "#P30_CRACHA",
        ];
    
        const filtros = {
            x01: ip,
            x02: entradaDado,
            pageItems: pageItems.toString(), // Converte o array para String e envia para o processo ficando dessa forma "#CAMPO1,#CAMPO2,#CAMPO3", assim é possivel acessar os campos dentro do PL com essa chamada :CAMPO1
        };
    
        apex.server.process(
            "P30_BUSCA_USUARIO_APONT", 
            filtros, 
            {
                success: (pData) => {
                    loader.remove();
    
                    try {
                        const retorno = JSON.parse(pData);
    
                        if (retorno.success) {
                            
                            if (!retorno.usuarioApontamento) {
                                $("#P30_CRACHA").focus().select();
                            } else {
                                $s("P30_CRACHA", null);
                                $s("P30_USUARIO_APONTAMENTO", retorno.usuarioApontamento);
                                $("#P30_ENTRADA_DADO").focus();
                            }
                        } else {
                            errorMessage({
                                title: message.ERRO,
                                message: retorno.message,
                            });
                        }
                    } catch (e) {
                        errorMessage({
                            title: message.ERRO,
                            message: e.message + "\n\n" + pData,
                        });
                    }
                },
                dataType: "TEXT",
                error: (err) => {
                    loader.remove();
                    errorMessage({
                        title: message.ERRO,
                        message: err,
                    });
                },
            }
        );
    }
    ```
    
- Processo PL/SQL
    
    ```sql
    DECLARE
      --
      V_IP           VARCHAR2(30)  := APEX_APPLICATION.G_X01;
      V_ENTRADA_DADO VARCHAR2(250) := APEX_APPLICATION.G_X02;
      --
      CURSOR C_USUARIO IS
        SELECT NOME
          FROM USUARIO_ATM
         WHERE CRACHA = :P30_CRACHA;
      --
      V_USUARIO  C_USUARIO%ROWTYPE;
      --
    BEGIN
      --
      OPEN C_USUARIO;
      FETCH C_USUARIO INTO V_USUARIO;
      CLOSE C_USUARIO;
      --
      APEX_JSON.OPEN_OBJECT;
      APEX_JSON.WRITE('success', TRUE);
      APEX_JSON.WRITE('usuarioApontamento', V_USUARIO.NOME);
      APEX_JSON.CLOSE_OBJECT;
      --
    EXCEPTION
      WHEN OTHERS THEN
        SALVA_LOG_APEX_P(P_ERRO        => SQLERRM,
                         P_STACK_TRACE => DBMS_UTILITY.FORMAT_ERROR_BACKTRACE); -- Chamada da aplicação 114, para gerar o log no coletor, demais aplicação é não utilizado isso
        APEX_JSON.OPEN_OBJECT;
        APEX_JSON.WRITE('success', FALSE);
        APEX_JSON.WRITE('message', FORMATA_MENSAGEM_ERRO_F(P_MENSAGEM_ERRO => SQLERRM,
                                                           P_ERRO_GENERICO => 'S')); -- Parâmetro P_ERRO_GENERICO, define que será uma mensagem padrão genérica, e não a mensagem de erro de fato, também utilizado somente na aplicação 114
        APEX_JSON.CLOSE_OBJECT;
    END;
    ```
    

## Fechamento Automático de Mensagens

- Imagem
    - Realizando a chamada do código abaixo é exibido uma mensagem de confirmação na tela.
    - Essa mensagem fica fixa ali até o usuario clicar no `“X”` , porém conseguimos manipular isso com uma função direto na página 0 para fechar automático x segundos
    
    ```jsx
    apex.message.showPageSuccess("Registro salvo.");
    ```
    
    ![image.png](image%204.png)
    
- Criar um Page Load na página 0 e adicionar o código abaixo.
    
    ```jsx
    apex.message.setThemeHooks({
      beforeShow: function(pMsgType, pElement$){
        setTimeout(function() {
          $('.t-Body-alert .t-Alert').fadeOut('slow');
        }, 3000);  
      }
    });
    ```
    

## Tradução

[Apex 107 – Tradução de Aplicações.](https://www.notion.so/Apex-107-Tradu-o-de-Aplica-es-1998206545998016b884f53655db047c?pvs=21)

- Código da utils.js importado na static files da aplicação
    
    ```jsx
    /*
    // Padrão de objeto de parâmetros que devem ser enviados para as funções de erro.
    // Pode ser modificado e novos parâmetros podem ser acrescentados conforme necessário.
    const config = {
        title: message.ERRO             // Define o título do modal. Deve ser enviado "message.ERRO" ou outro título definido no objeto "message" no arquivo "utils.js". Caso obrigatório. Se não for enviado, o título não aparecerá no modal do "swal".
        message:                        // Define a mensagem de erro. Este campo é obrigatório.
        dangerMode:                     // Define se o modal terá as propriedades de "dangerMode". O padrão é "false". Deve ser enviado "true" caso necessário.
        closeOnClickOutside:            // Define se o modal fecha ao clicar fora dele. O padrão é "true". Deve ser enviado "false" para impedir o fechamento ao clicar fora.
        closeOnEsc:                     // Define se o modal fecha ao pressionar a tecla "Esc". O padrão é "true". Deve ser enviado "false" para impedir o fechamento ao pressionar "Esc".
        draggable: true                 // Se true, deixa o modal arrastável
        functionProcessAfterSwal:       // Função a ser executada ao fechar o modal de erro.
        functionProcessAfterSwalTrue:   // Função a ser executada ao clicar em "Sim" no modal.
        functionProcessAfterSwalFalse:  // Função a ser executada ao clicar em "Não" no modal.
    }
    */
    
    const message = {
        ERRO: apex.lang.getMessage("KND_ERRO"),
        ERRO_AO_APONTAR: apex.lang.getMessage("KND_ERRO_AO_APONTAR"),
        ERRO_AO_SALVAR: apex.lang.getMessage("KND_ERRO_AO_SALVAR"),
        ERRO_AO_GERAR_RELATORIO: apex.lang.getMessage("KND_ERRO_AO_GERAR_RELATORIO"),
        SIM: apex.lang.getMessage("KND_SIM"),
        NAO: apex.lang.getMessage("KND_NAO")
    }
    
    function errorMessage(config) {
        
        const swalPromise = swal({
            title: config.title,
            text: config.message,
            dangerMode: config.dangerMode ? true : false,
            closeOnClickOutside: config.dangerMode ? false : true,
            closeOnEsc: config.dangerMode ? false : true,
            icon: "error",
        });
    
        removerArrastabilidadeModal();
    
        return swalPromise.then(() => {
            if (typeof config.functionProcessAfterSwal === "function") config.functionProcessAfterSwal();
        });
    }
    
    function confimMessage(config) {
        swal({
            title: config.title,
            text: config.message,
            icon: "success",
        }).then(() => {
            if (typeof config.functionProcessAfterSwal === "function") config.functionProcessAfterSwal();
        });
    }
    
    function alertMessageNoYes(config) {
        swal({
            title: config.title,
            text: config.message,
            icon: "warning",
            dangerMode: config.dangerMode,
            buttons: {
                cancel: {
                    text: message.NAO,
                    value: false,
                    visible: true,
                    className: "",
                    closeModal: true,
                },
                confirm: {
                    text: message.SIM,
                    value: true,
                    visible: true,
                    className: "",
                    closeModal: true,
                },
            },
        }).then(() => {
            if (value) {
                if (typeof config.functionProcessAfterSwalTrue === "function") config.functionProcessAfterSwalTrue();
            } else {
                if (typeof config.functionProcessAfterSwalFalse === "function") config.functionProcessAfterSwalFalse();
            }
        });
    }
    
    // Deixa o modal swal arrastável
    function tornarModalArrastavel(selector = ".swal-modal") {
        removerArrastabilidadeModal(selector); // <- limpa o que já tinha
    
        const modal = document.querySelector(selector);
        if (!modal) return;
    
        // Centraliza sem usar transform
        const { innerWidth, innerHeight } = window;
        modal.style.position = "fixed";
        modal.style.left = (innerWidth / 2 - modal.offsetWidth / 2) + "px";
        modal.style.top = (innerHeight / 2 - modal.offsetHeight / 2) + "px";
        modal.style.transform = "";
        modal.style.margin = "0";
        modal.style.right = "auto";
    
        modal.style.cursor = "move";
    
        let isDragging = false;
        let offsetX = 0, offsetY = 0;
    
        function onMouseMove(e) {
            if (!isDragging) return;
            modal.style.left = (e.clientX - offsetX) + "px";
            modal.style.top = (e.clientY - offsetY) + "px";
        }
    
        function onMouseUp() {
            isDragging = false;
            document.body.style.userSelect = "";
            document.removeEventListener("mousemove", onMouseMove);
            document.removeEventListener("mouseup", onMouseUp);
        }
    
        modal.addEventListener("mousedown", function (e) {
            isDragging = true;
            offsetX = e.clientX - modal.offsetLeft;
            offsetY = e.clientY - modal.offsetTop;
            document.body.style.userSelect = "none";
            document.addEventListener("mousemove", onMouseMove);
            document.addEventListener("mouseup", onMouseUp);
        });
    }
    
    function removerArrastabilidadeModal(selector = ".swal-modal") {
        
        const modal = document.querySelector(selector);
        if (!modal) return;
    
        // Limpa estilo do cursor
        modal.style.cursor = "";
    
        // Remove event listeners se ainda tiver
        modal.onmousedown = null;
        document.onmouseup = null;
        document.onmousemove = null;
    
        // Reset estilo visual do modal
        modal.style.position = "";
        modal.style.left = "";
        modal.style.top = "";
        modal.style.transform = "";
        modal.style.margin = "";
        modal.style.right = "";
    }
    
    ```
    
- Código padrão para chamar um processo
    - Javascript
        
        ```jsx
        function buscaUsuario() {
            const loader = apex.widget.waitPopup();
            
            const pageItems = [
                "#P30_CRACHA",
            ];
        
            const filtros = {
                x01: ip,
                x02: entradaDado,
                pageItems: pageItems.toString(),
            };
        
            apex.server.process(
                "P30_BUSCA_USUARIO_APONT", 
                filtros, 
                {
                    success: (pData) => {
                        loader.remove();
        
                        try {
                            const retorno = JSON.parse(pData);
        
                            if (retorno.success) {
                                
                                if (!retorno.usuarioApontamento) {
                                    $("#P30_CRACHA").focus().select();
                                } else {
                                    $s("P30_CRACHA", null);
                                    $s("P30_USUARIO_APONTAMENTO", retorno.usuarioApontamento);
                                    $("#P30_ENTRADA_DADO").focus();
                                }
                            } else {
                                errorMessage({ // chamada padrão criada dentro do utils.js
                                    title: message.ERRO,
                                    message: retorno.message,
                                });
                            }
                        } catch (e) {
                            errorMessage({
                                title: message.ERRO,
                                message: e.message + "\n\n" + pData,
                            });
                        }
                    },
                    dataType: "TEXT",
                    error: (err) => {
                        loader.remove();
                        errorMessage({
                            title: message.ERRO,
                            message: err,
                        });
                    },
                }
            );
        }
        ```
        

## Padrões para novas páginas

- Idioma Utilizado
    - É necessário definir um padrão de idioma. Em todo o ERP e objetos do banco utiliza-se o Português, porém no Apex há inconsistência: algumas aplicações têm funções em JavaScript escritas em inglês e outras em português.
    
- Campos
    - Criar campos sempre com o padrão `P(n)_NOME_CAMPO`
        - (n) → É o número da página
    
- Botões
    - Não precisam ter o prefixo `P_(n)`
    
- Processos
    - Seguir o mesmo padrão dos campos: `P(n)_NOME_CAMPO`
    
- Códigos em JavaScript
    - Centralizar todos os códigos JavaScript como funções na opção **Function and Global Variable Declaration** da página
    - Validações de campos obrigatórios, devem ser feitas na primeira Dynamic Action
        - Código
            
            
            ![image.png](image%205.png)
            
            ![image.png](image%206.png)
            
            ```jsx
            apex.message.clearErrors();
            
            if (!$v('P30_USUARIO_APONTAMENTO')) {
                apex.message.showErrors([{
                    type: "warning",
                    location: "inline",
                    pageItem: "P30_CRACHA",
                    message: apex.lang.getMessage("KND_CRACHA_DEVE_SER_INFORMADO")
                }]);
                apex.da.cancelEvent.call(this)
            };
            
            ```
            
    - Existem ressalvas que devem ser consultadas com seu analista em caso de dúvidas
    
- List of Values (LOV)
    - Sempre criar LOVs no Shared Components da aplicação
    - Avaliar a possibilidade de reutilizar LOVs entre aplicações diferentes.
        
        > Reutilizar LOVs entre aplicações melhora a usabilidade e a manutenção, pois quando uma LOV é modificada, a alteração é replicada para todas as aplicações que a utilizam.
        > 
    

## Relatórios

- Layout Tela Gerar Relatório
    1. Bloco Collapsible
    2. Campos de Até em baixo do inicial, utilizar CSS Classes `.esconde-label` no **Appearance** do campo, isso para o **Até** ficar colado com o **De**
        - Adicionar no CSS Inline da página
            
            ```jsx
            .esconde-label > .t-Form-labelContainer {
              display: none;
            }
            ```
            
    3. Definir o Value Placeholder no formato `- Selecione um (campo) -`
        - Caso o campo tenha o **Display Null Value** = “Ativo”, no campo **Null Display Value** Adicionar o mesmo termo do place Holder
    
    ![image.png](image%207.png)
    
- Page Load
    - JavaScript
        
        ```jsx
        const loader = apex.widget.waitPopup();
        
        apex.server.process(
            "P8_CARREGA_CONFIGURACAO",
            { 
            },
            {
                success: (pData) => {
                    loader.remove();
                    try {
                        const retorno = JSON.parse(pData);
                        
                        if (retorno.success) {
                          
                          Object.entries(retorno.config).forEach(([campo, valor]) => {
                              $s(campo, valor);
                          });
                          
                        } else {
                            swal({
                                title: "Erro",
                                text: retorno.message,
                                icon: "error",
                            });
                        }
                    } catch (e) {
                        swal({
                            title: "Erro",
                            text: e.message + "\n\n" + pData,
                            icon: "error",
                        });
                    }
                },
                dataType: "TEXT",
                error: (err) => {
                    loader.remove();
                    swal({
                        title: "Erro",
                        text: err,
                        icon: "error",
                    });
                },
            }
        );
        ```
        
    - Processo PL/SQL
        
        ```sql
        BEGIN
          --
          APEX_JSON.OPEN_OBJECT;
          APEX_JSON.WRITE('success', TRUE);
          GERA_OBJ_CONFIG_USUARIO_APEX_P (P_PROGRAMA => 'CREC7');
          APEX_JSON.CLOSE_OBJECT;
          --
        EXCEPTION
          WHEN OTHERS THEN
            APEX_JSON.WRITE('success', FALSE);
            APEX_JSON.WRITE('message', FORMATA_MENSAGEM_ERRO_F(P_MENSAGEM_ERRO => SQLERRM));
            APEX_JSON.CLOSE_OBJECT;
        END;
        ```
        
    
- Botão Salvar Configurações
    - JavaScript
        - Global Page
            
            ```jsx
            function buildKeyValueArray () {
                const radioEnum = {     
                    P8_QUEBRA_EMP_UNI : "Tipo de quebra",
                    P8_QUEBRA_ESTAB : "Tipo de quebra",
                    P8_AGRUPAMENTO : "Agrupar por",
                    P8_CLASSIFI_ORDEM : "Ordenação",
                    P8_CLASSIFI_ORDEM_2 : "Ordenação",
                    P8_CLASSIFI_ORDEM_3 : "Ordenação",
                };
            
                const fieldArr = [];
                const valueArr = [];
                const labelArr = [];
                const valueDisplayArr = [];
            
                apex.page.forEachPageItem(
                    $("#wwvFlowForm"),
                    function (el, name) {
                        const fieldType = $(el).attr("type");
                        const value = apex.item(name).displayValueFor($(el).val());
            
                        if (fieldType === "radio") {
                            if ($(el).val() === $v(name)) {
                                fieldArr.push(name);
                                valueArr.push($(el).val());
                                labelArr.push(radioEnum[name]);
                                valueDisplayArr.push(value);
                            }
                        } else if (fieldType === "checkbox") {
                                fieldArr.push(name);
                                labelArr.push(apex.item(name).displayValueFor($(el).val()));
                            if ($(el).prop("checked")) {
                                valueArr.push("S");
                                valueDisplayArr.push("Sim");
                            } else {
                                valueArr.push("N");
                                valueDisplayArr.push("Não");
                            }
                        } else if (fieldType === "text") {
                            fieldArr.push(name);
                            valueArr.push($(el).val());
                            labelArr.push(apex.item(name).displayValueFor($(el).val()));
                            valueDisplayArr.push($("#" + name + "_LABEL").html());
                        } else if ($(el).val()) {
                          
                              const key = $("label[for='" + name + "']").html();
                          
                              fieldArr.push(name);
                              valueArr.push($(el).val());
                          
                              if (labelArr.indexOf(key) >= 0) {
                                  
                                  const isMultiSelection =
                                      $(el).val().indexOf(":") === -1;
            
                                  const newIntervalValue =
                                      isMultiSelection &&
                                      `${valueDisplayArr[labelArr.indexOf(key)]} a ${value}`;
                                
                                  valueDisplayArr[labelArr.indexOf(key)] = newIntervalValue;
                              } else {
                                  labelArr.push(key);
                                  valueDisplayArr.push(value);
                              }
                        }
                    },
                    true
                );
                return {
                    fieldArr,
                    valueArr,
                    labelArr,
                    valueDisplayArr,
                };
            }
            ```
            
        - Botão
            
            ```jsx
            const loader = apex.widget.waitPopup();
            
            let pageItems = [];
            const { fieldArr,
                    valueArr,
                    labelArr,
                    valueDisplayArr } = buildKeyValueArray ();
            console.log(fieldArr);
            console.log(valueArr);
            console.log(labelArr);
            console.log(valueDisplayArr);
            
            apex.page.forEachPageItem(
                $("#wwvFlowForm"),
                function (el, name) {
                    pageItems.push(`#${name}`);
                },
                true
            );
            
            apex.server.process(
                "P8_SALVA_CONFIGURACAO",
                { 
                    pageItems: pageItems.toString(),
                    f01: fieldArr,
                    f02: valueArr, 
                    f03: labelArr,
                    f04: valueDisplayArr 
                },
                {
                    success: (pData) => {
                        loader.remove();
                        try {
                            const retorno = JSON.parse(pData);
            
                            if (retorno.success) {
                               apex.navigation.dialog.close(true);
                            } else {
                                swal({
                                    title: "Erro",
                                    text: retorno.message,
                                    icon: "error",
                                });
                            }
                        } catch (e) {
                            swal({
                                title: "Erro",
                                text: e.message + "\n\n" + pData,
                                icon: "error",
                            });
                        }
                    },
                    dataType: "TEXT",
                    error: (err) => {
                        loader.remove();
                        swal({
                            title: "Erro",
                            text: err,
                            icon: "error",
                        });
                    },
                }
            );
              
            ```
            
    - Processo PL/SQL
        
        ```sql
        DECLARE
          --
          V_CAMPO         APEX_APPLICATION_GLOBAL.VC_ARR2 := APEX_APPLICATION.G_F01; -- Array com todos os nome dos campos da página
          V_VALOR         APEX_APPLICATION_GLOBAL.VC_ARR2 := APEX_APPLICATION.G_F02; -- Array com o valor de todos os campos em tela
          V_LABEL         APEX_APPLICATION_GLOBAL.VC_ARR2 := APEX_APPLICATION.G_F03; -- Array com o Label de todos os campos em tela
          V_VALOR_DISPLAY APEX_APPLICATION_GLOBAL.VC_ARR2 := APEX_APPLICATION.G_F04; -- Array com o Valor selecionado em Tela, Exemplo um Checkbox selecionado o valor basetable é "S", aqui vem o termo "Sim", 
                                                                                     -- o mesmo vale para radio group, pega o Label do valor em tela selecionado.
          --
        BEGIN
          --
          FOR I IN 1..V_CAMPO.COUNT
          LOOP
            --
            -- Problemas que podemos ter: A TBL (Array) acima pode vir um menor que o outro, exemplo 3 deles vem com 12 registros e um vem com 11, 
            -- isso vai gerar um erro ao tentar acessar o valor, necessario testar bem para ver se vai acontecer isso e caso acontecer, identificar o por que e tentar resolver.
            --
            ATUALIZA_CONFIG_USUARIO_APEX_P (P_PROGRAMA   => 'CREC7',
                                            P_CAMPO      => V_CAMPO(I),
                                            P_VALOR      => V_VALOR(I),
                                            P_DESCRICAO  => V_LABEL(I),
                                            P_VALOR_TELA => V_VALOR_DISPLAY(I));
            --
          END LOOP;
          --
          APEX_JSON.OPEN_OBJECT;
          APEX_JSON.WRITE('success', TRUE);
          APEX_JSON.CLOSE_OBJECT;
          --
        EXCEPTION
          WHEN OTHERS THEN
            APEX_JSON.OPEN_OBJECT;
            APEX_JSON.WRITE('success', FALSE);
            APEX_JSON.WRITE('message', FORMATA_MENSAGEM_ERRO_F(P_MENSAGEM_ERRO => SQLERRM));
            APEX_JSON.CLOSE_OBJECT;
        END;
        ```
        

## Padrão de Layout

- Telas de Início
    - Deve ter Cards de todas as telas da aplicação, todas essas telas que são chamadas pelos card existe.
    
    ![image.png](image%208.png)
    
    ![image.png](image%209.png)
    
- Campos
    - Definir campos como Large
        - Pode ser definido o Large no Region que ele replica para os itens dentro dele
    - Definir o Value Placeholder no formato `- Selecione um (campo) -`
        - Caso o campo tenha o **Display Null Value** = “Ativo”, no campo **Null Display Value** Adicionar o mesmo termo do place Holder
    - Padrão de alinhamento
        
        
        |  | **Varchar** | **Valor** | **Quantidade** | **Percentual** |
        | --- | --- | --- | --- | --- |
        | **Label** | ← Esquerda | → Direita | → Direita | → Direita |
        | **Valor** | ← Esquerda | → Direita | → Direita | → Direita |
        | **Máscara** |  | 999**G**999**G**990**D**00 | 999**G**999**G**990**D**0000 | 999**G**999**G**990**D**00 |
    
    ![image.png](image%2010.png)
    
    ![image.png](image%2011.png)
    
- Interactive Report
    - Não é possível implementar a funcionalidade "selecionar todos" nos checkboxes
    - Padrão de alinhamento
        
        
        |  | **Varchar** | **Valor** | **Quantidade** | **Percentual** | **Checkbox** | **Botão** |
        | --- | --- | --- | --- | --- | --- | --- |
        | **Label** | ← Esquerda | → Direita | → Direita | → Direita | ↔ Centro | ↔ Centro |
        | **Valor** | ← Esquerda | → Direita | → Direita | → Direita | ↔ Centro | ↔ Centro |
        | **Máscara** |  | 999**G**999**G**990**D**00 | 999**G**999**G**990**D**0000 | 999**G**999**G**990**D**00 |  |  |
    
    ![image.png](image%2012.png)
    
- Classic Report
    - Possibilidade de ter um selecionar todos
    - Padrão de alinhamento
        
        
        |  | **Varchar** | **Valor** | **Quantidade** | **Percentual** | **Checkbox** | **Botão** |
        | --- | --- | --- | --- | --- | --- | --- |
        | **Label** | ← Esquerda | → Direita | → Direita | → Direita | ↔ Centro | ↔ Centro |
        | **Valor** | ← Esquerda | → Direita | → Direita | → Direita | ↔ Centro | ↔ Centro |
        | **Máscara** |  | 999**G**999**G**990**D**00 | 999**G**999**G**990**D**0000 | 999**G**999**G**990**D**00 |  |  |
    
    ![image.png](image%2013.png)