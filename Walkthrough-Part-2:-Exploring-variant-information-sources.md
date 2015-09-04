# Walkthrough Part 2: Exploring variant information sources

## Variant page, no notes recorded yet

The variant page displays ClinVar accession data, which makes an assertion about the variant's effect. In this case, the variant is reported to cause "autosomal recessive congenital ichthyosis". No Genevieve notes exist yet.

![Variant RCVA, no notes](https://github.com/PersonalGenomesOrg/genevieve/blob/master/docs/images/20150904_genevieve_variant_noeval.png)

***

## ClinVar Accession

The main goal of Genevieve is to comment on ClinVar's assertion of **"autosomal recessive congenital ichthyosis"**. Is this a well-established effect? How strong is the evidence for this?

Let's see what information ClinVar has...

![Select ClinVar link]
(https://github.com/PersonalGenomesOrg/genevieve/blob/master/docs/images/20150904_genevieve_variant_selectclinvar.png)

***

![Clinvar]
(https://github.com/PersonalGenomesOrg/genevieve/blob/master/docs/images/20150904_clinvar_assertion.png)

***

### Follow evidence to OMIM...

At the bottom of this accession page, we can see that there is one submitter: Online Mendelian Inheritance in Man (OMIM). For OMIM submissions, there is typically a link to commentary on the variant within OMIM. Let's follow that and see what OMIM had to say...

![Clinvar]
(https://github.com/PersonalGenomesOrg/genevieve/blob/master/docs/images/20150904_clinvar_selectomim.png)

***

![OMIM information](https://github.com/PersonalGenomesOrg/genevieve/blob/master/docs/images/20150904_omim_variant.png)

### Follow links to PubMed

There's a link to an article listing on PubMed within ClinVar's variant page. It's also listed here on OMIM, with some context. This article looks like the source of the ClinVar assertion.

![Follow Pubmed link](https://github.com/PersonalGenomesOrg/genevieve/blob/master/docs/images/20150904_omim_getpaper.png)

***

![Pubmed abstract]
(https://github.com/PersonalGenomesOrg/genevieve/blob/master/docs/images/20150904_pubmed_abstract.png)

## ExAC allele frequency data

Genevieve provides a link to where ExAC allele frequency data would theoretically be found on the ExAC website. If the link doesn't work, ExAC probably doesn't know about the variant. (It might be extremely rare – or it might not be within the "exome" regions covered by ExAC's data.)

![Select ExAC link](https://github.com/PersonalGenomesOrg/genevieve/blob/master/docs/images/20150904_genevieve_variant_selectexac.png)

In this case, the link worked. ExAC has allele frequency data.

![ExAC data](https://github.com/PersonalGenomesOrg/genevieve/blob/master/docs/images/20150904_exac_allele_freq.png)

### Adding ExAC data to notes

Genevieve defaults to ClinVar's ESP allele frequency data, if available. ExAC data is more precise (it has many more samples), so we might want to start drafting our Genevieve notes with this data...

![adding notes from ExAC data]
(https://github.com/PersonalGenomesOrg/genevieve/blob/master/docs/images/20150904_genevieve_variant_notes1.png)

***

## Prevalence of the condition

One last piece of information we should gather is **prevalence**. Comparing the prevalence of a condition to the variant's allele frequency can be extremely useful evidence for understanding a reported effect.

![Search for prevalence]
(https://github.com/PersonalGenomesOrg/genevieve/blob/master/docs/images/20150904_google_prevalence.png)

A quick search brings us to this information from Orphanet:

![Orphanet prevalent information]
(https://github.com/PersonalGenomesOrg/genevieve/blob/master/docs/images/20150904_orphanet_prevalence.png)

***

###**[Continue to Part 3: add notes & update the genome report →](https://github.com/PersonalGenomesOrg/genevieve/wiki/Walkthrough-Part-3:-Add-notes-&-update-the-genome-report)**