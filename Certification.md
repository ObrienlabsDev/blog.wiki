# AI in Canada
- https://www.educanada.ca/start-commencez/ai-ia.aspx?lang=eng
- https://diro.umontreal.ca/english/programs/graduate-programs/specialized-graduate-diploma-in-machine-learning/

# Google Cloud Certification
## GCP Certification
- https://cloud.google.com/learn/certification
- PCA
- PC Data - do PCD and PCDB together
- PC Database
- PCD Developer do PCDE and PCD together

- PCDE DevOps
- PCSE do PCSE and PCNE together
- PCNE
- ACE do ACE before PCA
- CDL do CDL to get familiar with the testing environment

### Areas to review
- [Binary Authorization](https://cloud.google.com/binary-authorization) - only trusted containers are deployed to GKE or Cloud Run
- non-GKE deployment frameworks like appspot
- [Firebase Test Lab](https://firebase.google.com/docs/test-lab) iOS and Android testing
- Pub/Sub - triage producer perf
- gke horizontal pod autoscaling
- GKE autopilot security - https://unit42.paloaltonetworks.com/gke-autopilot-vulnerabilities/
- Service Perimeter - https://cloud.google.com/vpc-service-controls/docs/service-perimeters

## Google Professional DevOps Engineer
### SRE Principles
Google has defined Site Reliability Engineering tenets.

- Emergency Response (MTTR, MTTF)
- Capacity Planning
- Change Management
- Error Budget
- Monitoring (Alerts, Tickets, Logging/Metrics)
- Provisioning

In the [Google Professional Cloud DevOps Engineer Certification](https://cloud.google.com/learn/certification/guides/cloud-devops-engineer) exam - 25% of the questions are on SRE principles in section 3

See Chapter 4 of "Google Cloud for DevOps Engineers" for the 25 Page SRE section - https://www.google.ca/books/edition/Google_Cloud_for_DevOps_Engineers/DH8zEAAAQBAJ?hl=en&gbpv=1


### Links
- https://sre.google/
- https://sre.google/books/



## Google Professional Machine Learning Engineer
- https://cloud.google.com/learn/certification/machine-learning-engineer
- 1 time practice test per org - https://docs.google.com/forms/d/e/1FAIpQLSeYmkCANE81qSBqLW0g2X7RoskBX9yGYQu-m1TtsjMvHabGqg/viewform 
- 
### PMLE Training
- https://www.cloudskillsboost.google/paths/17/course_templates/8


### PMLE Notes
- Machine Learning Crash Course https://developers.google.com/machine-learning/crash-course/representation/cleaning-data
- learn gradient ascent and expand the partial derivative section - "the negative of the gradient vector points into the valley" https://developers.google.com/machine-learning/crash-course/reducing-loss/gradient-descent
- deep field before deep learning https://esahubble.org/images/heic0611b/ https://simbad.u-strasbg.fr/simbad/sim-id?Ident=Hubble+Ultra+Deep+Field
- https://en.wikipedia.org/wiki/Comparison_of_deep_learning_software
- tree classifier using area under the curve - https://dmip.webs.upv.es/papers/ICML2002presentation.pdf - the greater AUC means better positive/negative classification
- XGBoost - https://xgboost.readthedocs.io/en/stable/tutorials/model.html https://www.analyticsvidhya.com/blog/2018/09/an-end-to-end-guide-to-understand-the-math-behind-xgboost/#:~:text=XGBoost%20is%20a%20machine%20learning,won%20several%20machine%20learning%20competitions.
- https://medium.com/google-cloud/vertex-ai-pipelines-vs-cloud-composer-for-orchestration-4bba129759de#:~:text=Vertex%20AI%20Pipelines%20is%20serverless,Even%20with%20GPUs%20if%20needed.
- https://cloud.google.com/blog/products/ai-machine-learning/schedule-and-execute-notebooks-with-vertex-ai-workbench
- https://codelabs.developers.google.com/vertex_notebook_executor#0
- https://www.tensorflow.org/guide/tpu#distribution_strategies
- TPU nodes(gRPC)/VMs(ssh) and twisted topology https://cloud.google.com/tpu/docs/system-architecture-tpu-vm
- TPU V4 up to 2048 TPU cores - https://cloud.google.com/tpu/docs/supported-tpu-configurations
- JAX Autograd (automated gradient function) and XLA (Accelerated Linear Algebra - see cuBLAS) https://jax.readthedocs.io/en/latest/
- https://neptune.ai/blog/retraining-model-during-deployment-continuous-training-continuous-testing
- hashing or homomorphic encryption https://fastdatascience.com/sensitive-data-machine-learning-model/
- TensorFlow Data Validation and Pandas https://www.tensorflow.org/tfx/data_validation/get_started
- TensorFlow from Google Brain https://en.wikipedia.org/wiki/TensorFlow#TensorFlow
- Batch and Streaming data processing https://beam.apache.org/
- https://medium.com/mlpoint/pandas-for-machine-learning-53846bc9a98b
- training with mini-batch gradient descent https://towardsdatascience.com/batch-mini-batch-stochastic-gradient-descent-7a62ecba642a
- https://en.wikipedia.org/wiki/Regularization_%28mathematics%29
- training with L1 regularization (prevent overfitting) https://towardsdatascience.com/regularization-in-deep-learning-l1-l2-and-dropout-377e75acc036
- small normalized wide dataset (reduce feature scaling for training) https://developers.google.com/machine-learning/data-prep/transform/normalization
- PCA https://www.analyticsvidhya.com/blog/2022/07/principal-component-analysis-beginner-friendly/
- reduce ML latency https://cloud.google.com/architecture/minimizing-predictive-serving-latency-in-machine-learning#optimizing_models_for_serving
- https://en.wikipedia.org/wiki/Decision_tree_pruning
- https://en.wikipedia.org/wiki/Confusion_matrix
- https://www.tensorflow.org/guide/keras/serialization_and_saving
- https://www.tensorflow.org/guide/saved_model
- https://cloud.google.com/vertex-ai/docs/model-registry/introduction

- https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc
- https://colab.research.google.com/github/Fraud-Detection-Handbook/fraud-detection-handbook/blob/main/Chapter_4_PerformanceMetrics/ThresholdBased.ipynb
- https://colab.research.google.com/github/Fraud-Detection-Handbook/fraud-detection-handbook/blob/main/Chapter_4_PerformanceMetrics/ThresholdFree.ipynb
- https://cloud.google.com/storage/docs/encryption
- https://cloud.google.com/vertex-ai/docs/workbench/managed/schedule-managed-notebooks-run-quickstart
- https://cloud.google.com/vertex-ai/docs/pipelines/run-pipeline
- https://cloud.google.com/architecture/setting-up-mlops-with-composer-and-mlflow
- https://cloud.google.com/tpu/docs/intro-to-tpu#when_to_use_tpus
- https://www.tensorflow.org/guide/distributed_training
- https://www.tensorflow.org/tutorials/distribute/multi_worker_with_ctl
- https://cloud.google.com/dlp/docs/transformations-reference#transformation_methods
- https://cloud.google.com/blog/products/identity-security/next-onair20-security-week-session-guide
- https://cloud.google.com/dlp/docs/creating-job-triggers
- https://www.tensorflow.org/tfx/guide/tfdv
- https://cloud.google.com/tensorflow-enterprise/docs/overview
- https://cloud.google.com/architecture/ml-modeling-monitoring-analyzing-training-server-skew-in-ai-platform-prediction-with-tfdv
- https://developers.google.com/machine-learning/crash-course/representation/cleaning-data
- https://developers.google.com/machine-learning/testing-debugging/metrics/interpretic
- https://developers.google.com/machine-learning/crash-course/regularization-for-sparsity/l1-regularization
- https://developers.google.com/machine-learning/crash-course/feature-crosses/video-lecture
- https://cloud.google.com/blog/products/ai-machine-learning/building-ml-models-with-eda-feature-selection
- https://developers.google.com/machine-learning/crash-course/regularization-for-sparsity/l1-regularization
- https://cloud.google.com/vertex-ai/docs/training/hyperparameter-tuning-overview
- https://cloud.google.com/vertex-ai/docs/vizier/overview
- https://google-cloud-pipeline-components.readthedocs.io/en/google-cloud-pipeline-components-1.0.7/google_cloud_pipeline_components.v1.hyperparameter_tuning_job.html#google_cloud_pipeline_components.v1.hyperparameter_tuning_job.HyperparameterTuningJobRunOp
- https://developers.google.com/machine-learning/testing-debugging/common/model-errors#establish-a-baseline
- https://cloud.google.com/automl-tables/docs/evaluate#evaluation_metrics_for_regression_models
- https://developers.google.com/machine-learning/glossary#baseline
- https://cloud.google.com/ai-platform/training/docs/training-at-scale
- https://cloud.google.com/ai-platform/training/docs/machine-types#scale_tiers
- https://cloud.google.com/vertex-ai/docs/training/distributed-training
- https://cloud.google.com/ai-platform/training/docs/overview#distributed_training_structure
- https://github.com/tensorflow/mesh
- https://cloud.google.com/vertex-ai/docs/featurestore/overview#benefits
- https://cloud.google.com/architecture/ml-on-gcp-best-practices#model-deployment-and-serving
- https://cloud.google.com/memorystore/docs/redis/redis-overview
- https://cloud.google.com/vertex-ai/docs/experiments/tensorboard-overview
- https://cloud.google.com/vertex-ai/docs/ml-metadata/introduction
- https://cloud.google.com/vertex-ai/docs/pipelines/visualize-pipeline
- https://cloud.google.com/architecture/ml-modeling-monitoring-automating-server-data-skew-detection-in-ai-platform-prediction
- https://cloud.google.com/vertex-ai/docs/model-monitoring/overview
- https://cloud.google.com/automl-tables/docs/problem-types
- https://cloud.google.com/blog/products/gcp/predicting-community-engagement-on-reddit-using-tensorflow-gdelt-and-cloud-dataflow-part-2
- https://www.tensorflow.org/tutorials/keras/regression
- https://www.tensorflow.org/tutorials/keras/classification
- https://cloud.google.com/architecture/best-practices-for-ml-performance-cost
- https://www.tensorflow.org/lite/performance/model_optimization
- https://www.tensorflow.org/tutorials/images/transfer_learning
- https://developers.google.com/machine-learning/data-prep/construct/sampling-splitting/imbalanced-data
- https://colab.research.google.com/github/tensorflow/docs/blob/master/site/en/tutorials/structured_data/imbalanced_data.ipynb
- https://colab.research.google.com/github/stellargraph/stellargraph/blob/master/demos/calibration/calibration-node-classification.ipynb
- https://developers.google.com/machine-learning/glossary#calibration-layer
- https://developers.google.com/machine-learning/testing-debugging/common/overview
- https://developers.google.com/machine-learning/crash-course/regularization-for-simplicity/l2-regularization
- https://developers.google.com/machine-learning/crash-course/regularization-for-sparsity/l1-regularization
- https://cloud.google.com/bigquery-ml/docs/preventing-overfitting
- https://www.tensorflow.org/tutorials/keras/overfit_and_underfit
- https://www.tensorflow.org/tensorboard/get_started
- https://cloud.google.com/architecture/guidelines-for-developing-high-quality-ml-solutions#guidelines_for_model_quality
- https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning#data_and_model_validation
- https://cloud.google.com/architecture/implementing-deployment-and-testing-strategies-on-gke
- https://cloud.google.com/architecture/application-deployment-and-testing-strategies#choosing_the_right_strategy
- https://cloud.google.com/vertex-ai/docs/general/deployment
- https://docs.seldon.io/projects/seldon-core/en/latest/analytics/routers.html
- https://cloud.google.com/blog/topics/developers-practitioners/add-preprocessing-functions-tensorflow-models-and-deploy-vertex-ai
- https://www.tensorflow.org/tutorials/customization/custom_layers
- https://www.tensorflow.org/api_docs/python/tf/keras/layers/Lambda
- https://developers.google.com/machine-learning/guides/rules-of-ml#rule_32_re-use_code_between_your_training_pipeline_and_your_serving_pipeline_whenever_possible
- https://cloud.google.com/vertex-ai/docs/pipelines/lineage
- https://cloud.google.com/vertex-ai/docs/ml-metadata/tracking
- https://cloud.google.com/vertex-ai/pricing
- https://cloud.google.com/architecture/ml-on-gcp-best-practices#operationalized-training
- https://cloud.google.com/architecture/ml-on-gcp-best-practices#organize-your-ml-model-artifacts
- https://www.tensorflow.org/lite/performance/post_training_quantization#:~:text=Post%2Dtraining%20quantization%20is%20a,little%20degradation%20in%20model%20accuracy.
- https://developers.google.com/machine-learning/data-prep/construct/sampling-splitting/imbalanced-data
- 


## Links
- [GCP Flowcharts](https://grumpygrace.dev/posts/gcp-flowcharts/#compute)
- [sathishvj - all exam prep](https://sathishvj.medium.com/on-passing-all-google-cloud-certifications-54b2cc1e428c)
- https://sites.google.com/robertsonmarketing.com/digitalassetdownloadportal/digital-toolkit?authuser=0
- https://docs.google.com/document/d/1geAYSKyh4i44LNYNHxbwggicfjRBkoleGWWfgx-LBI0/edit?resourcekey=0-U_Za7iSr-3Z7zVOtHe7gWQ

# AWS Certification
- https://aws.amazon.com/partners/training/aws-partner-learning-plans/
- 500 per professional and 300 per associate passed if a current AWS partner (2500/year) - https://partnercentral.awspartner.com/partnercentral2/s/scorecard https://partnercentral.awspartner.com/partnercentral2/s/APFPFundingLandingPage https://partnercentral.awspartner.com/partnercentral2/s/resources?Id=0690L000005I9F5QAK
- https://explore.skillbuilder.aws/learn/lp/1672/aws-solution-architect-professional-certification-partner-learning-plan
- https://aws.amazon.com/certification/certified-cloud-practitioner/ https://d1.awsstatic.com/training-and-certification/docs-cloud-practitioner/AWS-Certified-Cloud-Practitioner_Exam-Guide.pdf
- https://explore.skillbuilder.aws/learn/course/14637/play/82859/overview-and-instructions-official-practice-exams

### AWS SAP: Solutions Architect Professional
- https://www.credly.com/badges/4aa1c878-bd30-45d6-b822-44ee4df4301f

## Azure Certification
- https://learn.microsoft.com/en-us/credentials/certifications/exams/az-900/
- https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900
- https://learn.microsoft.com/en-us/credentials/certifications/exams/az-900/#two-ways-to-prepare
- https://ignite.microsoft.com/?wt.mc_ID=ignite2023_esc_corp_bn_oo_docsbanner_bigdocsbanner_mslearn
- https://query.prod.cms.rt.microsoft.com/cms/api/am/binary/RE4J5ea

### AZ-204 : Developing Solutions for Microsoft Azure
- after getting your AZ-900 to get faalmiliar with the way azure exams are done - start on your developer/architect certifications
- 
https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-204

### AZ-305 : Azure Solutions Architect Expert
- https://learn.microsoft.com/en-us/credentials/certifications/azure-solutions-architect/?WT.mc_id=Azure_BoM-wwl
## NVidia Certifiaction

## Java Certification

## Linux Foundation Certification for Kubernetes
- https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/
## Apple Swift Certification
- https://developer.apple.com/learn/
- https://certiport.pearsonvue.com/Certifications/Apple/App-Dev-With-Swift/Overview