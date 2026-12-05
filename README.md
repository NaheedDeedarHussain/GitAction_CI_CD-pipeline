<!-- Docker Commands : -->

docker build -t calculator-tests .
docker run --rm calculator-tests

<!-- *********************************************** -->

C:\Users\hp\Desktop\calculator>docker run --rm calculator-tests
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collecting ... collected 1 item

test_calculator.py::test_add PASSED                                      [100%]

============================== 1 passed in 0.03s ===============================

<!-- *********************************************** -->
<!-- #         Yeh workflow kya karega?
# Jab aap GitHub par code push karein ya pull request banayein, workflow:
# Code GitHub se lega.
# Dockerfile se Docker image build karega.
# Container chala kar uske andar pytest tests run karega.
# Test pass hon to run par green check mark dikhayega; fail hon to red cross.

# git add .github/workflows/docker-ci.yml
# git commit -m "Add Docker build and test workflow"
# git push
# Note: Yeh image GitHub par test ke liye build hoti hai,
#  magar kisi registry mein publish nahi hoti. Image publishing agla alag qadam hai. -->

<!-- Output ka matlab hai ke Docker container ke andar aapka test kamyabi se pass hua:
collected 1 item — aik test mila.
test_calculator.py::test_add PASSED — calculator ka test pass hua.
1 passed — kul aik test pass hua, koi fail nahi hua.
Yani Docker image sahi bani, container chala, aur uske andar Python test bhi theek chala. Ab agla qadam hai GitHub Actions workflow mein Docker image build karna add karna—taake har push par GitHub bhi yeh Docker test automatically chala sake. -->

<!-- # git add .github/workflows/docker-publish.yml
# git commit -m "Add Docker image publishing workflow"
# git push

# C:\Users\hp\Desktop\calculator\.github\workflows\tests.yml -->