## Listar as Fotos salvas de um aluno

Quando uma foto é submetida, dois parâmetros são obrigatórios:
* **course**: ID do curso ao qual será acessado.
* **user**: ID do usuário que é enviado a foto.

Além destes, opcionalmente, você pode enviar outros dois campos:

* **key1** e **key2** que pode ser usado para salvar alguma informação extra para listar as fotos:

```sh
curl -X POST https://[SUACONTA].faceauthentic.com.br/api/v1/Foto/list \
  -H 'authorization: HMAC-SHA-1-SeuTOKEN...' \
  -d 'course=123&user=456'
```

```sh
curl -X POST https://[SUACONTA].faceauthentic.com.br/api/v1/Foto/list \
  -H 'authorization: HMAC-SHA-1-SeuTOKEN...' \
  -d 'course=123&user=456&key1=usuario@email.com'
```

### retorno

Retorno é um JSON contendo um Array das capturas existentes

## Resetar a foto principal

Caso algum aluno tenha problema com a foto principal e seja necessário resetar a foto principal a API é:

```sh
curl -X POST https://[SUACONTA].faceauthentic.com.br/api/v1/Foto/resetdefault \
  -H 'authorization: HMAC-SHA-1-SeuTOKEN...' \
  -d 'course=123&user=456'
```

Dois parâmetros são obrigatórios:
* **course**: ID do curso ao qual será acessado.
* **user**: ID do usuário que é enviado a foto.

## Deletar uma foto

Na api de listagem, há o ID da foto e este ID é necessário para excluir esta foto.

```sh
curl -X POST https://[SUACONTA].faceauthentic.com.br/api/v1/Foto/delete \
  -H 'authorization: HMAC-SHA-1-SeuTOKEN...' \
  -d 'id=765'
```

PS: Caso a foto apagada seja a principal, na próxima captura ele fará a captura novamente da imagem principal.
