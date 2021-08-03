When an annotation element (e.g., set of intervals or mutations) overlaps multiple kilobase-scale regions in the mutation map, DigDriver averages the mutation rates across the regions. This works well and produces well-calibrated P-values so long as the element spans only a small number of contiguous (or nearly contiguous) kilobase-scale regions such that the mutation rate does not vary dramatically between them. In the event that an element is very large (i.e., > 1Mb) or spans multiple chromosomes, the P-value should be calculated via convolution. Here we demonstrate how to do this by example: we will calculate the P-value for cryptic splice mutations in CGC tumor suppressor genes.

We assume you have the file `Pancan_SNV_MNV_INDEL.splice_cryptic.results.txt` (available on the data portal) to hand.

In an interactive python session:
```
>>> import pandas as pd; import scipy.signal
>>> df_splice = pd.read_table('Pancan_SNV_MNV_INDEL.splice_cryptic.results.txt')
>>> tsg = pd.read_table('genes_CGC_TSG.txt', names=['GENE']
>>> df_splice_tsg = df_splice[df_splice.ELT.isin(df_tsg.GENE)]
>>> OBS = int(df_splice_tsg.OBS_SNV.sum())
>>> k = OBS + 100
>>> a = np.hstack([np.array([scipy.stats.nbinom.pmf(i, df_splice_tsg.ALPHA, 1 / (1 + df_splice_tsg.THETA * df_splice_tsg.Pi_SUM)) for i in range(k)]).T,
...           scipy.special.betainc(k+1, df_splice_tsgs.ALPHA, 1-1 / (1 + df_splice_tsg.THETA * df_splice_tsg.Pi_SUM)).values.reshape(-1, 1)]
...     )
>>> conv = scipy.signal.convolve(a[0, :], a[1, :], method='direct')
>>> conv = np.concatenate([conv[:k], [np.sum(conv[k:])]])
>>> for row in a[2:, :]:
...     conv = scipy.signal.convolve(conv, row, method='direct')
...     conv = np.concatenate([conv[:k], [np.sum(conv[k:])]])

>>> pval = sum(conv[OBS:])]
>>> print(pval)
```   