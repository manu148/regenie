# regenie 4.1.3.1 with --reri

Patch of regenie v4.1.3.1 (MIT license). Changes:

1. New option `--reri` (step 2, `--bt`, `--interaction <E>` with E coded 0/1).
   It implies `--no-condtl` and adds two rows per variant:
   - `ADD-INT_RERI`    : RERI per copy of ALLELE1
   - `ADD-INT_RERI_A0` : RERI per copy of ALLELE0
   RERI = OR11 - OR10 - OR01 + 1 from the E + G + GxE model; SE by the delta method;
   CHISQ = (RERI/SE)^2. With Firth, the covariance is the Wald matrix at the Firth estimates.
2. Fix for binary traits with --no-condtl: when ALLELE1 is the major allele, regenie fits
   the minor allele. The `ADD-INT_<E>` beta was printed with the wrong sign (non-Firth) or
   for the other allele (Firth). It is now the E effect for ALLELE1, like the other rows.
   `--print-vcov` output is also for ALLELE1 now.
All other output rows are unchanged.

## Load the built image and push it to Docker Hub (public repository)

    docker load -i regenie-reri_4.1.3.1-reri1.tar.gz
    docker tag regenie-reri:4.1.3.1-reri1 <dockerhub_user>/regenie-reri:4.1.3.1-reri1
    docker login
    docker push <dockerhub_user>/regenie-reri:4.1.3.1-reri1

## Or build it from source

    docker build --platform linux/amd64 -t <dockerhub_user>/regenie-reri:4.1.3.1-reri1 .

## All of Us (dsub)

    us-central1-docker.pkg.dev/all-of-us-rw-prod/aou-rw-gar-remote-repo-docker-prod/<dockerhub_user>/regenie-reri:4.1.3.1-reri1
