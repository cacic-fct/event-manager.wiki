# Encoding da identificação do certificado
Para reduzir o consumo de espaço no BD, preferiu-se realizar o *encoding* em `BASE64` à armazenar *hashes*.  
Prefere-se `BASE64` à `BASE32` por conta do tamanho da string. Como há o QR Code para a verificação, não há a preocupação em digitar o código manualmente.