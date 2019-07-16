# Demand

## Problem description and context

_Please describe the starting situation and larger context that leads to a demand for this solution. Which problems will this project solve?_

The goal of this project is to allow saving data from TEM experiments in a format that allows subsequent reproducible,  automated processing and interpretation without human intervention, for example for data repositories, automated experiments or data mining.

Since TEMs are complex and flexible instruments with many error sources, data from TEM experiments has to be connected to a rather comprehensive set of metadata to be interpretable. The types of metadata that humans understand -- settings like magnification, camera length, rotation, spot size etc -- are different from the parameters that algorithms need -- parameter maps and affine transformations between vector spaces. Furthermore, the complex beam path through a TEM allows many ways to introduce cross-terms to the mappings. 

Example: In pixelated STEM, the position on the detector is in a first approximation a function of the scattering angle. However, the beam has a finite convergence angle, which means the scattering angle and the angle range in the primary beam are convoluted on the detector.  If the focus is not perfectly in the sample plane, the system acts as a pinhole camera and projects a shadow image of the sample on the detector. In this case, a complex combination of the position on the sample, incident beam angle and scattering angle are mapped to detector coordinates. That means the detector image is a convoluted tomographic view of the sample from different angles and positions, additionally convoluted with scattering. Furthermore, if the descan in a STEM experiment is not 100 % calibrated, which is the usual case, this mapping is a function of scan position.

To add even more complexity, both the illumination and the projection are impacted by optical aberrations. Drifts at any point in the column can introduce a wide range of effects that may strongly impact the mappings and change over time. Furthermore, it means that the mappings have non-linear terms.

The beams in the instrument are coherent, which means the detector image is an interference pattern.

The imaging characteristics and the beam-sample interactions are a function of beam energy, which means that each beam energy setting needs its own calibration and the energy profile of the beam is part of the mapping function.

Furthermore, each individual detector has a unique imaging characteristic that maps intensity to numerical output, which has to be accounted for if absolute intensity values are to be derived.

Parameters from the instrument are generally input values to the controllers that can be different from the actual values due to drifts or other error source. As an example, the stages are generally by orders of magnitude too unprecise to yield reliable sample coordinates at the instrument resolution.

In consequence, relevant parameters for interpretation have to be determined with calibration measurements, have to accompany the data as ancillary files, and/or have to be determined or corrected in post-processing. Furthermore, users often have to perform image simulations to verify the connection between an assumed model of the sample and the recorded data. What is to be simulated and how to implement the simulation depends on the nature of the sample and the interactions and properties that are of interest.

Currently, TEM requires human insight during both data acquisition and data processing, with the exception of a few specialized and uniform workflows such as Cryo EM or fault analysis for the semiconductor industry. The metadata is tailored to the type of experiment. In many cases it is contextual and/or stored in a way that is not machine-readable. Making _all_ required metadata available, standardized and machine-readable is a key enabler for widespread use of automated workflows as described in the first paragraph.

## Current solutions

_Please describe how the problem is currently addressed and why these solutions are inadequate and should be improved. Which alternatives exist today? Are similar solutions available commercially? Please specify._

Currently, Cryo EM acquires data with a highly standardized and uniform workflow for sample preparation, instrument calibration, acquisition and processing. Essentially, the only difference between experiments is the type of protein that is being imaged. Here, the MRC format is well-established and successful. The effective instrument model is very simple since the TEM is operated under very uniform conditions for very uniform samples.

For other experiments, in particular in materials science, a tailored solution for sample preparation, imaging and data processing is developed for each experiment. Currently, various software solutions implement their own corrections and the correct parameters have to be determined for each software individually. Here, a standardized way to save parameters and perform corrections and mappings accordingly in an automated fashion is needed. Pixelated STEM in particular allows to re-process a data set with new algorithms to gain new insights.

## Benefits of new solution

_Please describe which benefits a better solution can have. In particular, point out cost and time savings and new scientific results. Which ongoing or planned projects will benefit from a better solution?_

A standardized, re-usable model or "digital twin" of an instrument that can be easily integrated in various software solutions can interpret metadata for the user and perform parameter mappings as required for subsequent processing steps. Having this as a separate, re-usable component brings several advantages:

* The interpretation of the metadata is uniform, reproducible and verifiable against the explicit model. This is a prerequisite for a standardized file format.
* The model has to be developed and maintained only once, which means that the development effort for each software is reduced.
* The development can be performed collaboratively by vendors and development teams of several specific software solutions. This helps to bring more developers and users together.

## Users

_Who might be interested in using the new solution? Please try to quantify how many units will be needed in the long run and how often they will be used. Who is the target audience?_

The primary users are developers for TEM data acquisition, processing and simulation solutions. They integrate the component into their own solutions to interpret metadata and perform mappings accordingly.

Instrument operators might interact with the model through a suitable interface to understand how various settings influence the mapping or the resulting data.

Between 10 and 20 software solutions could potentially integrate the component. The potential indirect user base is the entire TEM community.

Furthermore, the approach might be applicable in other fields.

# Requirements

## Use scenarios

_Please describe step by step how and by whom the new solution will be used. Clearly describe who is doing what, in particular if different types of users can be expected. Please highlight actions that will be performed very often and distinguish main applications and optional side applications._

A user records TEM data. The instrument saves all relevant parameters in an automated and standardized fashion. Possibly, the virtual twin is initialized with the assumed parameters and consistency between the parameters and the result is verified. Possibly, the model helps to generate correction data files already during acquisition, such as tracking sample drift etc.

A user opens a file with TEM data using a software that incorporates the digital twin. The software initializes the model with the metadata and then uses the model to calculate mappings that are relevant for the interpretation of the data and to choose appropriate display modes for the type of data.

The model is initialized with appropriate parameters and helps to calculate/simulate detector images as a function of real-world instrument settings. Possible applications:

* Develop and test special imaging modes. TODO Link to Vincenzo's work!
* Generate input beam profiles for simulations?
* Project a simulation result in such a way that it corresponds to a real-world detector image, including a range of possible instrument errors.
  * Generate input data for training neural networks that covers a wide range of possible instrument conditions from a much smaller "master" simulation result.
  * Build an instrument simulator for training purposes.

Generally, four different modes should be possible:

* Forward projection of coordinates
  * Example: Input is scan position index, output is position in sample coordinates of each scan position.
* Forward projection of images
  * Example: Input is a beam profile, output is a simulated detector image 
* Backwards projection of coordinates
  * Example: Input is detector pixel index, output is a scattering angle
* Backwards projection of images
  * Example: Input is a shifted detector image with pillow distortion and binning in one direction, output is a centered image with square, linear mapping between pixel index and physical coordinates.

Considerations for specific TEM imaging modes are described in the following sections.

### Pixelated STEM

* Mapping between scan coordinate (navigation dimension) in the data and scan position (and/or orientation) in the sample coordinate system
  * Very common is rectangular scanning in X and Y direction
  * Less common are vector scans, scans of other axes such as tilt, and multidimensional scans such as tilt or focus series
  * The information is required to display the data correctly and attach a scale bar to the navigation dimensions.
  * Error sources: Sample drift, scan noise, stage positioning error, optical aberrations
* Mapping between detector position and scattering angle
  * Quantitative collection angles for virtual detectors
  * Quantitative scattering angle for interpreting diffraction experiments
  * Error sources: Descan error, charging, optical aberrations
* Mapping between incident shape of illumination, beam shape in the sample, and position on the detector
  * Size and shape of bright field disk
  * Range of scattering angles at the sample
  * Spot size
* Mapping between sample position relative to incident beam and position on the detector (less important)
  * Scale bars for pinhole shadow image of the sample on the detector
  * Parameters for tomographic interpretation, ptychography and such.

### EELS

* Mapping between scan position and sample position like in [Pixelated STEM](#pixelated-stem).
* Mapping between energy / energy loss and position on the detector
* Depending on settings, mapping between sample position and position on the detector.

### EDX

* Mapping between scan position and sample position like in [Pixelated STEM](#pixelated-stem).

### TEM imaging

* TODO expand with more expertise
* Mapping between sample position and position on the detector
* Defocus and aberrations

### Detector-specific

* Mapping between detector readout value and intensity.
  * Gain map, dark image, dead pixels, hot pixels.
* Mapping between detector channels (pixel) and physical coordinates in the detector reference frame

## Demand uncertainties

_Which aspects of the project are currently uncertain? Which future events might change the demand and requirements?_

Since TEM is a wide field with active development, in particular in the area of data science and automated interpretation, this analysis only covers a subset of all current possible applications and will be extended to cover future applications that are not known today.

The required level of detail will depend on the application. Simply assigning correct scale bars can work with a very basic model, while developing non-standard imaging modes like in Q-SORT http://www.qsort.eu/ might require a full instrument simulation with all lenses, apertures etc.

It might be necessary to choose different implementations, depending if a fast linear approximation or a very detailed non-linear mapping is better. The back-end implementation should therefore be separated from the front-end API so that the simulator/mapper can be extended and swapped out without requiring changes in the code that uses the model.

A single data file might come with a range of different metadata sets that were generated independently. These might include:

* Settings as the instrument control software received them -- stage positions, parameters based on instrument calibrations such as magnification etc
* Actual physical parameters linked to the instrument hardware such as drive currents for coils in free lens control.
* Correction values from post-processing during acquisition -- drift correction for series imaging etc.
* Correction values from calibration experiments -- imaging reference samples, vacuum reference, ronchigram, ...
* Correction values from subsequent processing steps -- fitting a descan error as a linear gradient on the zero order peak position, for example.

The system should therefore include provisions to initialize several instances of a model with different parameters and to allow users to choose which models and parameters to use.

## Interface with existing systems

_Please describe clearly with which existing or planned systems the new solution will interact._

The system should be integrated in a wide range of TEM data processing software. Examples include LiberTEM, Hyperspy, Digital Micrograph, Nion Swift

It should be possible to generate suitable parameter sets for a range of file formats. If possible, embedded metadata from existing file formats should be usable. The core of the system should be independent of a particular encoding for raw data and metadata.

The NeXus standard is a promising candidate for encoding data and metadata for a system like this. NeXus should probably be the preferred reference implementation for an encoding of raw data and metadata.

It should be easy to develop implementations for different programming languages. That means at least the core of the system should not depend on specific language features or software libraries and only use features that can be reasonably expected to be available in most languages and environments, such as linear algebra routines and array programming.

Open question: How to integrate more specific models? Should we define interfaces so that users from new languages just have to develop a suitable wrapper for their environment?

If implementations in different languages exist, they should be verified to be equivalent in an automated fashion as part of a CI pipeline or similar.

The primary implementation should be in Python since that language is suitable for integration in all software solutions listed above (Digital Micrograph in an upcoming release).

Discussion with @sk1p: How to make sure that it can be integrated in solutions that don't support Python? Perhaps it would make sense to do prototyping in Python and then port the whole thing to C with a Python interface when the system starts to converge towards a first real release?

## Operating conditions

_Please describe in which environments the new solution will operate._

The solution will be embedded in a third-party application as a software library. That means a clear and concise API is the primary way of interaction. It should be very conservative in terms of dependencies and resource use, and it should in no way interfere with the normal ways of operation of the embedding application.

## Availability and reliability

_Will the solution be mission-critical for something? Which consequences would it have if the solution is not available or doesn’t function correctly? How can it be detected if the solution is not working correctly?_

Errors in the implementation may introduce hard-to-find errors in the data interpretation, with wide-reaching consequences for users, such as corrections or retractions of scientific papers, wasted time of instruments and personnel, and getting into [backwards compatibility issues](#testing-installation-and-service).

For that reason, the implementation should be reviewed and validated. Furthermore, it should be written in clear and simple code. It should include a comprehensive test suite for consistency and correctness.

## Performance

_Please include a description and clearly defined numerical value for all relevant performance criteria of the new solution. Examples would be base pressure, frame rate, sample size, temperature, and so on._

The solution should be suitable for using in high-throughput processing solutions like LiberTEM that handle double-digit GB/s data streams, potentially up to TB/s in the future.

Any part that touches real data, such as corrections for detector data, should be optimized for efficiency. Preferentially, the system should only calculate mappings and leave the high-throughput part to the embedding application.

Example: For correcting detector data for gain, dead pixels, distortion etc, calculate a sparse matrix that maps input channels to output channels with a dot product. Leave applying the dot product to the embedding application, which might have its own facilities to do that efficiently.

## Testing, installation and service

_Please describe any peculiarities that should be considered during testing, installation and servicing, such as complex preparations, dependencies on other projects or shutdown of important equipment._

Embedding this system in a new application will likely require a significant amount of work and perhaps structural changes to the embedding software. If possible, this project should support such activities and implement improvements of the system to help with integration, if applicable.

Updates and changes of the production release should be very conservative and transparent once the system is initially stabilized and in actual use. This system will be a mission-critical part for the embedding application. Consistency and backwards compatibility will be critical to ensure long-term interpretability of archived data. Changes over time may introduce hard-to-find errors, which means the system should be validated against a broad selection of reference data sets to always produce the same results as before. Users may even implement work-arounds for bugs that they find, even without knowing that the experienced behavior is a bug (Example: "Just multiply the result by pi, then it works, no idea why"). Fixing these bugs will then break the embedding application.

At the same time, it should be possible to introduce new features with a suitable process within reasonable time frames.

"Open for extension, closed for modification"?

Probably one should wait for quite some time until a release can be tagged as "ready for production and long-term archival" with an extended beta period.

How to handle a situation when different software packages happen to have a different understanding of parameters or introduce errors that lead to incompatibilities? To the very least, the name and version of the creating software and the version of the standard should always be documented.

Probably it will be advantageous for long-term stability and coherence of the standard to be strict and conservative about what input data is accepted and refuse to create or open invalid data. To the very least that should generate strong warnings.

## License

This software should be licensed under a weak copyleft license such as MIT or Apache since it will be part of a standardized file format definition and should be usable by closed-source software.

The source code and development process should be open, collaborative and transparent, for example on GitHub.

## Countries

_In which countries will the solution be made, transported or used? Are you aware of any important points, such as export restrictions?_

It will be used internationally. Currently, no restrictions are known. Patent issues should be evaluated and tracked.

## Lifetime and disposal

_What is the expected lifetime of the solution?_

The solution should have a very long lifetime since it will be required to interpret archived data in the future. An open source license will help to ensure that. A scheme for sustainability will be critical, for example under the umbrella of open data and open standard initiatives in the area.

## Safety concerns

_Which negative effects could the new solution have and which risks should be mitigated? What could impair the function of the solution? Please use your imagination!_

The main risk of this solution is introducing hard-to-find errors in the data interpretation.

Breaking backwards compatibility could introduce such errors or make older data hard to use.

Furthermore, changes might break downstream applications in various ways. If it is used in large data repositories and/or by many users, this might cause some resentment.

## Applicable standards

_Are you aware of any applicable standards or regulations for the solution?_

NeXus format, MRC format, other file formats
