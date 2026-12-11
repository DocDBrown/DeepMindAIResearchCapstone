# sourcing datasets

Creating or preparing a suitable dataset is a key step in developing your model. Depending on your project's domain, available resources, and existing data, you might build a dataset from scratch, reuse an existing one, or adapt and expand it with additional information.

## Option 1: Using an existing dataset

For many common tasks, other researchers or organizations have already built datasets that you can download and use according to their terms of use.

Some popular sources for datasets include:
    Kaggle Datasets
    Google Research Dataset Search
    HuggingFace Datasets
    “Awesome Public Datasets” on GitHub
    World Bank Open Data

## Option 2: Manual data construction

For more specialized projects, you will likely have to collect and annotate your dataset yourself. This, broadly, involves the following four steps:
    Write or collect text relevant to your domain.
    Create labeling guidelines. For example, for a classification task, you will have to come up with a set of classes. For a summarization task, you might define how long the summaries should be.
    Annotate the examples. For a classification task, this would involve adding the class label to each example. For a summarization task, you will have to write a summary for each example in your dataset.
    Validate quality and consistency. Verify that you have annotated the data consistently according to your guidelines. For example, it can be useful to ask a colleague or a friend to verify a subset of the examples to determine whether other people agree with your annotation decisions.

Data collection and annotation can require making many decisions. To learn more about how to best annotate your own data, refer to the Data Labeling use cases document by the Google Cloud team. 

## Option 3: Synthetic or augmented data

A promising approach for creating datasets can also be to use larger language models, such as Gemini. With this approach, you can generate a dataset with a bigger model, and you can then use this dataset to train a model for your specific task.

There are many data generation approaches involving large language models. One option is to start with a small set of examples; this is often referred to as a seed set. Then, use a large language model to expand that dataset, as outlined in the following two steps:
    Human-curated seed set: You start with a small set of high-quality, manually annotated examples for your task. For example, if you are developing a text classification model for agricultural topics, you could interview farmers to gather short statements about their farming challenges or practices. Each response could then be labeled into categories such as “soil issues”, “crop selection”, “weather impact”, or “pest management”. Note that collecting original data comes with responsibilities, and you should make sure you have everyone's consent that they are okay with their data being used for your project.
    Augmentation with a large language model.  As a second step, you can then use a large language model in combination with your seed dataset to create more examples. You can do this, for example, by prompting a model to paraphrase the existing example, so that you end up with more varied examples. Alternatively, you can use the examples in the seed set to instruct the model to generate additional examples that follow a similar style and format.

You may also be able to prompt the model with instructions to generate an entirely synthetic dataset from scratch without providing any seed examples. In this case, you will have to describe in the prompt what the individual examples should look like and which labels the model should consider. 

Synthetic dataset generation approaches can be very useful when labeled data is scarce, since it can allow you to generate a sufficiently large dataset. However, if you use a current generation large language model to generate examples, be aware that synthetic or augmented data can have limitations such as potential hidden biases, unexpected language patterns, or overfitting to the style of the model that generated it. Always make sure to inspect the synthetically generated examples and make sure the generated data matches your expectations.
Licensing

