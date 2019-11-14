A comparação acontece junto com envio da Foto. 

A primeira foto enviada sempre retornará sucesso e será marcada como foto default para comparações futuras. 

Quando uma foto é submetida, dois parâmetros são obrigatórios:
* **course**: ID do curso ao qual será acessado.
* **user**: ID do usuário que é enviado a foto.

Além destes, opcionalmente, você pode enviar outros dois campos:

* **key1** e **key2** que pode ser usado para salvar alguma informação extra para listar as fotos

```
curl https://[SUACONTA].faceauthentic.com.br/api/v1/Face/compare \
    -H 'authorization: HMAC-SHA512-...==' \
    -F "file=@foto-do-aluno.jpg" \
    -F "course=1" \
    -F "user=2"
```