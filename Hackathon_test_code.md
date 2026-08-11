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
% ERP = zeros(samples, trials+2, Muscles x4, Positions x2, Intensities x7, Conditions x2, Subjects x12);% samples,trials,4 muscles,1-27 positions,1-8 orientations,1-3 conditions(rest/iso/pegboard),Ps)

% MEPs=nan(6,2,     trials+1,numel(ms),numel(poss),numel(os),numel(cs),max(ps));% measures(onset,min,minT,max,maxT,P-P),times(post-TMS, pre-TMS),60 trials,4 muscles,1-27 positions,1-8 orientations,1-3 conditions(rest/iso/pegboard),Ps

