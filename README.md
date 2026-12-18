import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns
import numpy as np


def draw_cat_plot():
    # Import data
    df = pd.read_csv('medical_examination.csv')

    # Add overweight column
    df['overweight'] = (
        df['weight'] / ((df['height'] / 100) ** 2) > 25
    ).astype(int)

    # Normalize cholesterol and glucose
    df['cholesterol'] = df['cholesterol'].apply(
        lambda x: 0 if x == 1 else 1
    )

    df['gluc'] = df['gluc'].apply(
        lambda x: 0 if x == 1 else 1
    )

    # Convert data into long format
    df_cat = pd.melt(
        df,
        id_vars=['cardio'],
        value_vars=[
            'cholesterol',
            'gluc',
            'smoke',
            'alco',
            'active',
            'overweight'
        ]
    )

    # Group and count values
    df_cat = (
        df_cat.groupby(['cardio', 'variable', 'value'])
        .size()
        .reset_index(name='total')
    )

    # Draw categorical plot
    fig = sns.catplot(
        data=df_cat,
        x='variable',
        y='total',
        hue='value',
        col='cardio',
        kind='bar'
    ).fig

    fig.savefig('catplot.png')

    return fig


def draw_heat_map():
    # Import data
    df = pd.read_csv('medical_examination.csv')

    # Clean data
    df_heat = df[
        (df['ap_lo'] <= df['ap_hi']) &
        (df['height'] >= df['height'].quantile(0.025)) &
        (df['height'] <= df['height'].quantile(0.975)) &
        (df['weight'] >= df['weight'].quantile(0.025)) &
        (df['weight'] <= df['weight'].quantile(0.975))
    ]

    # Calculate correlation matrix
    corr = df_heat.corr()

    # Generate mask
    mask = np.triu(np.ones_like(corr, dtype=bool))

    # Set up the matplotlib figure
    fig, ax = plt.subplots(figsize=(12, 12))

    # Draw heatmap
    sns.heatmap(
        corr,
        mask=mask,
        annot=True,
        fmt='.1f',
        square=True,
        center=0,
        linewidths=0.5,
        cbar_kws={"shrink": 0.5}
    )

    fig.savefig('heatmap.png')

    return fig

This is the boilerplate for the Medical Data Visualizer project. Instructions for building your project can be found at https://www.freecodecamp.org/learn/data-analysis-with-python/data-analysis-with-python-projects/medical-data-visualizer
