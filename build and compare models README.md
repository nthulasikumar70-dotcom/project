import weka.core.Instances;
import weka.core.converters.CSVLoader;
import weka.classifiers.Classifier;
import weka.classifiers.functions.Logistic;
import weka.classifiers.trees.RandomForest;
import weka.classifiers.meta.FilteredClassifier;
import weka.filters.unsupervised.attribute.Remove;
import weka.filters.unsupervised.attribute.Reorder;
import weka.filters.unsupervised.attribute.Standardize;

import java.io.File;
import java.util.Random;

public class BreastCancerComparison {

    static void evaluate(String name, Classifier model,
                         Instances train, Instances test) throws Exception {

        model.buildClassifier(train);

        int tp = 0, tn = 0, fp = 0, fn = 0;

        // Malignant is the positive class
        for (int i = 0; i < test.numInstances(); i++) {

            double actual = test.instance(i).classValue();
            double predicted = model.classifyInstance(test.instance(i));

            String actualClass = test.classAttribute()
                    .value((int) actual);

            String predictedClass = test.classAttribute()
                    .value((int) predicted);

            if (actualClass.equals("M") &&
                predictedClass.equals("M")) {
                tp++;
            }
            else if (actualClass.equals("B") &&
                     predictedClass.equals("B")) {
                tn++;
            }
            else if (actualClass.equals("B") &&
                     predictedClass.equals("M")) {
                fp++;
            }
            else {
                fn++;
            }
        }

        double accuracy = (double)(tp + tn) /
                          (tp + tn + fp + fn) * 100;

        double precision = (double)tp / (tp + fp) * 100;
        double recall = (double)tp / (tp + fn) * 100;

        System.out.println("\n" + name);
        System.out.println("----------------------------");
        System.out.printf("Accuracy  : %.2f%%\n", accuracy);
        System.out.printf("Precision : %.2f%%\n", precision);
        System.out.printf("Recall    : %.2f%%\n", recall);

        System.out.println("\nConfusion Matrix:");
        System.out.println("              Predicted");
        System.out.println("              B      M");
        System.out.println("Actual B      " + tn + "      " + fp);
        System.out.println("Actual M      " + fn + "      " + tp);
    }

    public static void main(String[] args) throws Exception {

        // Load CSV dataset
        CSVLoader loader = new CSVLoader();
        loader.setSource(new File("breast-cancer.csv"));

        Instances data = loader.getDataSet();

        // Remove first column (ID)
        Remove remove = new Remove();
        remove.setAttributeIndices("1");
        remove.setInputFormat(data);
        data = weka.filters.Filter.useFilter(data, remove);

        // Move diagnosis column to the last position
        Reorder reorder = new Reorder();
        reorder.setAttributeIndices("2-last,1");
        reorder.setInputFormat(data);
        data = weka.filters.Filter.useFilter(data, reorder);

        // Set target column
        data.setClassIndex(data.numAttributes() - 1);

        // Stratified 80/20 split
        data.randomize(new Random(42));
        data.stratify(5);

        Instances train = data.trainCV(5, 0);
        Instances test = data.testCV(5, 0);

        System.out.println("BREAST CANCER CLASSIFICATION");
        System.out.println("Training samples: " + train.numInstances());
        System.out.println("Testing samples : " + test.numInstances());

        // Logistic Regression with Standardization
        Logistic logistic = new Logistic();

        Standardize standardize = new Standardize();

        FilteredClassifier logisticModel =
                new FilteredClassifier();

        logisticModel.setFilter(standardize);
        logisticModel.setClassifier(logistic);

        // Random Forest with 200 trees
        RandomForest forest = new RandomForest();
        forest.setNumIterations(200);
        forest.setSeed(42);

        // Evaluate both models
        evaluate("LOGISTIC REGRESSION",
                 logisticModel, train, test);

        evaluate("RANDOM FOREST",
                 forest, train, test);

        System.out.println("\nModel comparison completed!");
    }
}
