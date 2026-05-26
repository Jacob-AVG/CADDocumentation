---
type: AutoCADCommand
commandName: DealerPricing
blurb: Present the user with access to dealer pricing files and info
aliases: [DealerPricing]
tags: [AutoCADCommand,unreviewed]
cmdAliases:
categories: [Costing]
dwgtypes: 
  - "[[Any Drawing]]"
---
# DealerPricing
Present the user with access to dealer pricing files and info



![[DealerPricing-Dialog.png|FloatRight]]
Please be patient as the dialog opens, scanning the DealerPricing folder and spreadsheet take some time.
{{devNote(text:The "Wait" dialog should be used during scanning, to appease the impatient users.)}}
Select a category and manufacturer from the drop-down lists.
Upon selecting a manufacturer, the rest of the dialog will refresh with new information.
Here, you can find telephone numbers for various agents, such as the company, the representative, etc.

The following buttons are variously available, based upon availability of different data:
<dl>
	<dt><span class=cmdDialogButton>Email Representative</span></dt>
	<dd>If a email address is found,
	clicking this button will start an email to the representative in your Outlook client.</dd>

	<dt><span class=cmdDialogButton>Manufacturer Website</span></dt>
	<dd>If a manufacturer website is found,
	clicking this button will attempt to open the website in your default web browser.</dd>

	<dt><span class=cmdDialogButton>Dealer Pricing Website</span></dt>
	<dd>If a dealer pricing website is found,
	clicking this button will attempt to open the website in your default web browser.</dd>

	<dt><span class=cmdDialogButton>Distributor Website</span></dt>
	<dd>If a distributor website is found,
	clicking this button will attempt to open the website in your default web browser.</dd>

	<dt><span class=cmdDialogButton>Dealer Pricing File</span></dt>
	<dd>If a dealer pricing file is found in the dealer pricing folder,
	clicking this button attempts to open that file.</dd>

	<dt><span class=cmdDialogButton>PDF Brochure</span></dt>
	<dd>If a PDF brochure is found in the dealer pricing folder,
	clicking this button attempts to open that PDF.</dd>
</dl>

Clicking <span class=cmdDialogButton>OK</span> will close the Dealer Pricing Information dialog.
