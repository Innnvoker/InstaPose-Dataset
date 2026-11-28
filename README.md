# InstaPose

InstaPose recommends poses for photography by finding reference photos taken in similar settings and selecting a varied set of poses. [Read the ICCV 2025 workshop paper (PDF)](https://openaccess.thecvf.com/content/ICCV2025W/SAUAFG/papers/Ji_InstaPose_Scene-Aware_Pose_Recommendation_via_Vision_Transformers_and_Diversity-Optimized_Reranking_ICCVW_2025_paper.pdf).

## Dataset update

Our workshop paper describes the original collection of **247,201 photographs**. We screened the collection again with **LLaVA-OneVision-Qwen2-7B-OV-HF**, a vision-language model, to catch images of minors that the earlier filters might have missed. We removed images the model flagged as potentially depicting minors. The updated image count is **in the 230,000s**.

The original InstaPose release described in the paper is available as ten ZIP archives. [Download the original InstaPose dataset on Google Drive](https://drive.google.com/drive/folders/1j_4e3VyWzX_m_dqkzmum9J85oSMgcgwi?usp=drive_link).

## Request the updated dataset

To request Google Drive access, email the authors using the contact information on the first page of the paper. Include the email address you use for Google Drive, or let us know if you would like us to share the dataset with your university email address. [Paper and author contact information (PDF)](https://openaccess.thecvf.com/content/ICCV2025W/SAUAFG/papers/Ji_InstaPose_Scene-Aware_Pose_Recommendation_via_Vision_Transformers_and_Diversity-Optimized_Reranking_ICCVW_2025_paper.pdf)

## Original data source

We curated InstaPose from the **Instagram Influencer Dataset (Category Classified)** released by Seungbae Kim and colleagues. The source collection covers nine categories and 33,935 Instagram creators. To request the source data, use the form in Section I of the [authors’ dataset page](https://sites.google.com/site/sbkimcv/dataset/instagram-influencer-dataset).

The source authors provide the data for research and request citation of *Multimodal Post Attentive Profiling for Influencer Marketing*, by Seungbae Kim, Jyun-Yu Jiang, Masaki Nakada, Jinyoung Han, and Wei Wang (The Web Conference, 2020).

## Citation

If you use the dataset or build on any part of the InstaPose paper, please cite our workshop paper in your work.

Yu Ji and I-Han Hsiao. **InstaPose: Scene-Aware Pose Recommendation via Vision Transformers and Diversity-Optimized Reranking.** ICCV 2025 Workshops, pp. 2747–2753. [Open-access PDF](https://openaccess.thecvf.com/content/ICCV2025W/SAUAFG/papers/Ji_InstaPose_Scene-Aware_Pose_Recommendation_via_Vision_Transformers_and_Diversity-Optimized_Reranking_ICCVW_2025_paper.pdf) · [DOI](https://doi.org/10.1109/ICCVW69036.2025.00286)

```bibtex
@inproceedings{Ji_2025_ICCV,
  author    = {Ji, Yu and Hsiao, I-Han},
  title     = {InstaPose: Scene-Aware Pose Recommendation via Vision Transformers and Diversity-Optimized Reranking},
  booktitle = {Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV) Workshops},
  month     = {October},
  year      = {2025},
  pages     = {2747--2753}
}
```
