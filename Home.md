Использование:
    string thumbPrint = "Certificate thumbprint";
    string pwd = "Private key password"
    string signElementID = "signed-data-container"
    GostXadesBesService service = new GostXadesBesService(CryptoProviderTypeEnum.CryptoPRO);
    var signedXml = service.Sign(unSignedXml,signElementID, thumbPrint, pwd);