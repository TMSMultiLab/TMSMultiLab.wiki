%% HACKATHON analysis


% download data:
%	https://osf.io/2xytm/files/a2j8e

% open MATLAB

% Load data
load('P10_E14_group_data.mat');

% remove unneeded variables
clear CI M MEPmax MEPmin N N2 N1 S SE X XS XSE ans autolatency b bs c cb ci;

clear cols colsnum d d1 d2 data diffs ds e f folder fonts fs hl_dir i id j;

clear latency latnum lines m m1 markers maxmep mep mpos mx o p r s symbols t;

clear trials trials2 trig trigchan triglev tmss v ylimits xrange xrange2;

% MAIN VARIABLES:
% ERP = zeros(samples x1600, trials x20, Muscles x4, Site x2 (M1, IPL), Intensities x7, Conditions x2 (rest, active), Subjects x12);% samples, trials, 4 muscles, 2 positions, 7 intensities, 2 conditions(rest/pegboard), Ps)

% MEPs=nan(7, 2, trials+1, muscle, site, Intensity, condition (rest, active), max(ps));%
% 7:  1:latency (Bigoni method, but not reliable)
%     2: min amp
%     3: min lat
%     4: max amp
%     5: max lat
%     6: MEP amplitude (max-min)
%     7: RMS baseline

% OUTPUT = Latencies
%  7 intensities, 2 epochs (post, pre), 4 muscles, 2 conditions (rest, pegboard), 2 sites (M1, SMG), 12 measures, 12 participants
% 12 measures (intensity; max mV, max ms; min mV, min ms; 6=onset1; 7=onset2; 8=auto-onsets: Bigoni et al (2022))
% 7     2     4     2     2    12    12

% NEW DATA...
27000 x 1600; % trials x samples

% META-DATA
27000 x 15 meta-data (trial, muscle, site, intensity, condition, subject; min-amp, min-lat, max-amp, max-lat, p2p, rms, latency1, latency2, latencyB)



