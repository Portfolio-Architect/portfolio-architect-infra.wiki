# The Definition of "Done"

A ticket is not "Done" when the code is written. A ticket is **Done** only when all of the following are true:

- [ ] The code has been successfully pushed to its feature branch.
- [ ] You have written unit/integration tests that prove the code works and cover the main logic.
- [ ] The Jenkins pipeline for your Pull Request has run successfully (all tests pass, the build succeeds).
- [ ] The code has been reviewed and approved by the other team member.
- [ ] The Pull Request has been merged into the `main` branch.
- [ ] The final Jenkins deployment to our Kubernetes cluster from the `main` branch has succeeded.


# Определение "Готово" (Definition of "Done")

Задача не считается "Готовой", когда код просто написан. Задача **Готова** только тогда, когда выполнены все следующие условия:

- [ ] Код успешно отправлен в свою feature-ветку.
- [ ] Ты написал юнит/интеграционные тесты, которые доказывают, что код работает и покрывают основную логику.
- [ ] Jenkins pipeline для твоего Пул-Реквеста выполнился успешно (все тесты пройдены, сборка успешна).
- [ ] Код был проверен и одобрен другим членом команды.
- [ ] Пул-Реквест был слит в ветку `main`.
- [ ] Финальное развертывание (deploy) из ветки `main` в наш кластер Kubernetes через Jenkins прошло успешно.
