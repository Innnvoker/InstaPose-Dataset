# InstaPose-247k

InstaPose recommends photography poses that fit the scene in front of the camera. The system retrieves reference photos with similar backgrounds and selects a varied set of poses. **InstaPose-247k** is the reference collection used in the ICCV 2025 workshop paper.

**[Download InstaPose-247k on Google Drive](https://drive.google.com/drive/folders/1j_4e3VyWzX_m_dqkzmum9J85oSMgcgwi?usp=drive_link)** · **[Read the paper (PDF)](https://openaccess.thecvf.com/content/ICCV2025W/SAUAFG/papers/Ji_InstaPose_Scene-Aware_Pose_Recommendation_via_Vision_Transformers_and_Diversity-Optimized_Reranking_ICCVW_2025_paper.pdf)**

## Dataset

The paper reports **247,201 single-person photographs**. The selection process checks that the full body is visible, the subject is large enough to serve as a pose reference, and the image contains a real-world background. Section 3 of the paper describes the selection criteria.

The download folder contains ten ZIP archives, named `instapose_img_247k_part_01.zip` through `instapose_img_247k_part_10.zip`. Download all ten parts for the full release.

## Original data source

InstaPose-247k was curated from the **Instagram Influencer Dataset (Category Classified)** released by Seungbae Kim and colleagues. The original collection covers nine categories and 33,935 Instagram creators. For access to the original collection, use the request form in **Section I** of the [authors’ dataset page](https://sites.google.com/site/sbkimcv/dataset/instagram-influencer-dataset).

The source authors provide the data for research and request citation of *Multimodal Post Attentive Profiling for Influencer Marketing*, by Seungbae Kim, Jyun-Yu Jiang, Masaki Nakada, Jinyoung Han, and Wei Wang (The Web Conference, 2020).

## Paper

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
