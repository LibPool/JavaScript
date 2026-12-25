# cert-lifetime-check

> 标签: 47-day, acme, ca-browser-forum, cabforum, cert-manager, certbot, certificate, certificate-lifetime, certificate-validity, cfssl, ci, kubernetes, openssl, pki, ssl, tls, tls-baseline-requirements, x509

## 简介

Find the TLS certificate lifetimes your repo asks for (cert-manager duration, openssl -days, cfssl expiry) and say which are already past the CA/Browser Forum maximum (200 days since 2026-03-15) and which stop being issuable later (100 days from 2027-03-1

## 官网

- 官网：https://referencesource.org/tls-certificate-requirement-effective-dates/
- npm 页面：https://www.npmjs.com/package/cert-lifetime-check

## 历史版本号

- 当前版本：0.1.2

- 0.0.0-stage
- 0.1.0
- 0.1.1
- 0.1.2

## 获取地址

- npm 安装：`npm install cert-lifetime-check`
- npm registry：https://registry.npmjs.org/cert-lifetime-check
- Node 要求：>=14
