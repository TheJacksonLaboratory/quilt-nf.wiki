Secure shell login to Sumner2:
```bash
ssh login.sumner2.jax.org
```

Connect to a compute node to pull the repository:
```bash
srun -p compute -q batch -N 1 -n 1 --mem 2G -t 08:00:00 --pty bash
```

Clone repository or pull updates:
```bash
git clone https://github.com/TheJacksonLaboratory/quilt-nf.git && cd quilt-nf
```